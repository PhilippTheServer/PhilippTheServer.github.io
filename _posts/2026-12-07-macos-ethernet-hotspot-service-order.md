---
layout: post
title: "My Mac Lost Internet When I Plugged In Ethernet"
subtitle: "Keeping an iPhone hotspot for internet and a wired connection for local servers"
date: 2026-12-07 15:30:00 +0100
tags: [networking, dns]
description: "A wired LAN with no internet took over my Mac's default route. Changing the network service order kept the hotspot and the local servers reachable."
---

## Two working links at one site {#given}

I was at a work site whose internet connection was down. The servers I needed to reach were still on the site's network, but the connection I normally used to administer them depended on the site being online. I had a way around that: plug my Mac into the same local network with a USB Ethernet adapter and reach the servers directly. My iPhone was already providing internet access over Wi-Fi, so I expected to keep using it while I worked on the wired network.

Normally I reach those servers over a mesh VPN, which gives me a consistent way to connect without caring what address a server has on the network it's plugged into. That path was unavailable during the outage. Being physically on site made the address on the wire useful again: the Mac and the servers could exchange traffic through the local network without going out through the site's internet router. The phone solved the other half of the problem. It had its own upstream connection, so my Mac could still get online without waiting for the site to come back.

I plugged in the adapter and the Mac picked up a local address. The cable gave me a path to the servers, but as soon as I plugged it in, internet access stopped working. The Mac was still connected to the hotspot. I had two working links by the look of it, and plugging in the second one had somehow made the first less useful.

## Keeping both connections useful {#asked}

I could have unplugged the cable and gone back to the hotspot, but I still needed the local connection to do the work. I wanted both links up: Ethernet for the servers on the site's subnet and the phone for internet access. Since the Mac was still connected to the hotspot, I started by checking whether it was actually sending internet traffic that way.

That gave me two separate ways to tell whether a change worked. I needed to reach an internet destination with Ethernet still plugged in, and I needed to reach a server at its local address without disconnecting Wi-Fi. Testing just one of those would have been easy. Bringing back a web page didn't tell me whether I still had a path to the servers, and reaching a server over the cable said nothing about the path a web request was taking. I also didn't need to restore internet access for the site itself. This was about which connection my Mac used for its own traffic.

## A lease can still advertise a router {#context}

The site's DHCP server was still handing out leases. Along with a local address and subnet, it gave my Mac the address of the site's router. The hotspot also offered a router, which left macOS with two candidates for the *default route*: where to send traffic when there isn't a more specific route for the destination.

In this setup, macOS used the network service order to choose the primary connection. Since Ethernet ranked ahead of Wi-Fi, the wired router got the default route as soon as that service became active. From the Mac's point of view, the lease had supplied everything it needed to make that decision. The router could be reachable from my desk and still have nowhere to send the traffic next.

Here's what that looks like with example addresses. Suppose the cable puts the Mac at `192.0.2.23/24`, with a server at `192.0.2.40` and a wired router at `192.0.2.1`. The `/24` is the part that tells the Mac which addresses are on the directly connected subnet. To send a packet to `192.0.2.40`, it can deliver it over Ethernet to the server itself. To send a packet to an internet address that has no matching subnet or other specific route, it hands the packet to its default router instead. That second path depends on the router's upstream connectivity; the first doesn't even pass through the router.

The two routes coexist, and the same packet doesn't need both. A connected route for `192.0.2.0/24` takes precedence over the default route for a destination in that subnet because it's a narrower match. Changing which router supplies the default therefore doesn't make the other adapter useless. The service order matters for deciding which of the two uplinks gets the fallback traffic. The destination address still matters for deciding whether the fallback route is needed at all.

## Reading the order and the route {#solving}

I checked the service order alongside the routing table because either one on its own tells only half the story. `networksetup` shows the preference among configured services, including adapters that aren't plugged in. `route` shows which interface currently gets traffic that uses the default IPv4 route. The order can tell you why a connection is preferred; the route tells you whether that preference is in effect.

```bash
networksetup -listnetworkserviceorder
route -n get default | grep interface
```

My list had four Ethernet services ahead of Wi-Fi. I only needed to plug in one of them to give the wired router priority. That explained why the Wi-Fi indicator had been so unhelpful: it could correctly report a connection to my phone even while the Mac was sending internet traffic down the cable.

There's an easy detail to miss when reading those two commands together. The service order uses names you see in System Settings, such as `Wi-Fi` or the name of a USB adapter. The route lookup prints an interface name, such as `en0`. The service list includes the device name alongside the friendly service name, so you can match them up rather than assuming that a particular `en` number always means Wi-Fi. A Mac with several adapters in its history can have a longer list than the two connections you're actually using.

For diagnosis, it helps to run the route lookup without the filter as well. That keeps the gateway in view along with the interface, and `-n` avoids asking DNS to turn addresses into names while you're trying to work out whether the network is usable. You can also ask about an actual destination rather than just the default. Using the example server address from above, the two lookups would be:

```bash
route -n get default
route -n get 192.0.2.40
```

The useful comparison is between those two results once the service order is fixed. The default should name the hotspot's interface, and the server lookup should name the wired one. Replace `192.0.2.40` with the address you actually need to reach. A route lookup tells you what the Mac would try for that IPv4 destination; it doesn't tell you that the server will respond or that the router can forward traffic. That's why I still wanted to make a connection over each path after changing the setting.

This also gives you a way to tell when you've got a different problem. If the default route already points to Wi-Fi while a public site fails to load, promoting Wi-Fi again won't explain the failure. It could be the phone's own connection or a name lookup problem. And if the local server's address resolves to a Wi-Fi route, the fact that the Ethernet adapter has an address isn't enough. Checking the destination first keeps the debugging tied to the traffic you're actually trying to send.

## Putting the hotspot first {#solution}

I moved Wi-Fi and iPhone USB ahead of the Ethernet services. I made the change with `networksetup`; the same setting is in [System Settings → Network → Set Service Order](https://support.apple.com/guide/mac-help/change-order-network-services-mac-mchlp2711/mac), in the menu below the service list. If you use `networksetup -ordernetworkservices`, it expects the full list of service names in the new order.

On a Mac with several configured adapters, the graphical setting has one advantage: you can move Wi-Fi without retyping the names of all the services you're leaving alone. For the command-line version, keep the original list before editing it. That's both the source for the exact names and a record of how to put things back. I moved iPhone USB up as well so it would be preferred over the wired adapters if I connected the phone that way. The connection I verified during the incident was Wi-Fi.

With the cable still plugged in, the default-route check reported `en0`, the Wi-Fi interface on this Mac, and internet access worked again. I could also reach the servers by their wired addresses. Their subnet already had a route through Ethernet, and that route matched their addresses more specifically than the default route. Putting Wi-Fi first changed where the Mac sent traffic that didn't already have a better match. It didn't change how the Mac reached its wired neighbors.

There was one difference when connecting to the servers: DNS now came from the hotspot. The phone's resolver couldn't look up names that only the wired network's resolver knew, so I used the servers' LAN addresses. That gave me a way to check the wired path directly, without depending on which resolver the Mac was using.

### What the change doesn't carry over

A server can have several names and addresses, and switching to the local path can change which of them is useful. A name from the mesh may still resolve to an address on the mesh while that route is unavailable. A name known only to the site's DNS may fail to resolve at all once the Mac is using the hotspot's resolver. Neither tells you whether a server is reachable at its wired address. I already knew the LAN addresses for the servers I needed, so I could leave the DNS setup alone. If the work had depended on several services finding each other by name, I'd have had to account for local DNS separately.

I also checked that IPv4 forwarding was off on the Mac. It could use both connections for its own work without acting as a router between them. The servers were still using whatever gateway they had been configured to use; plugging in my laptop hadn't given them a route through my phone. That distinction matters on a work network. I wanted a way to administer the servers during an outage, not a way to give the entire network a cellular uplink.

### When I would use a different fix

The change suited a laptop that still needed Ethernet for nearby devices and still wanted the phone for internet. If I were setting up a dedicated wired link for a bench device, I'd consider configuring that Ethernet service with an address on the device's subnet and no default router. Then there'd be no competing wired default to sort out in the first place. On a shared site LAN I didn't need to pick a static address or give up DHCP just to change which existing connection the Mac preferred.

The other case is when a server belongs to a different wired subnet. If the Mac doesn't already have a route for that network, sending the default traffic to the hotspot might send the server's traffic there too. In that case the wired path needs its own route through the appropriate local router; reordering the services can't create it. I'd start with a lookup for the server address rather than adding routes based on what subnet I think it's on.

There's a less obvious case where both connections claim the *same* subnet. Imagine plugging into a bench network and joining a hotspot that happens to use the same private address range. Now a server address can match a connected subnet on both links. The simple reasoning from this incident, where Ethernet had a more specific match for the server and Wi-Fi only had the default, no longer tells you which link the traffic belongs on. I'd check the actual destination route and resolve the overlap before treating service order as the fix. For a bench setup under my control, giving the wired link a distinct subnet would make the intended path clear.

The commands above are looking at IPv4. A dual-stack connection can have a working route in one address family and a broken route in the other, while an app may try either one. That wasn't what I needed to diagnose here, but it affects how I'd read the same test elsewhere: `route -n get default` answering for IPv4 doesn't settle where IPv6 traffic goes. The destination the application is trying to reach is still the best place to start.

Finally, the preferred uplink at this site was an exception. On a network where Ethernet has working internet, I might want the original order again. Saving the old list is useful precisely because the fix was a preference change that applied beyond this one cable. The routes to directly connected subnets explain why the change was enough for the job at hand; they don't tell me which interface I'll want as the default next week.

## Which route does this address use? {#conclusion}

The next time a laptop loses internet when I plug in a cable, I'll check the default route before touching either connection. At this site, changing the service order was enough because the servers were on the subnet the Mac was already plugged into. If the servers had been behind another wired router, I'd have checked for a route to that subnet as well. The distinction that mattered was which path reached each destination, something the Wi-Fi icon was never going to tell me.
