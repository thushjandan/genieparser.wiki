```
lon-edge#show bgp all     
For address family: IPv4 Unicast


For address family: IPv6 Unicast

BGP table version is 5, local router ID is 10.254.254.0
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal, 
              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, 
              x best-external, a additional-path, c RIB-compressed, 
              t secondary path, 
Origin codes: i - IGP, e - EGP, ? - incomplete
RPKI validation codes: V valid, I invalid, N Not found

     Network          Next Hop            Metric LocPrf Weight Path
 *>   ::/0             ::                       0         32768 i
 *>   2001:DB8:CAFE::/48
                       2001:DB8:FACE:101:ECD:E9FF:FE4F:6801
                                                0             0 206618 64512 i
 *                     2001:DB8:FACE:101:ECD:E9FF:FE34:3A01
                                                0             0 206618 64512 i
 *>   2001:4860:4860::8844/128
                       ::                       0         32768 i
 *>   2001:4860:4860::8888/128
                       ::                       0         32768 i

For address family: IPv4 Multicast


For address family: L2VPN E-VPN


For address family: MVPNv4 Unicast
```

```
{
  "parsed": {
    "vrf": {
      "default": {
        "address_family": {
          "ipv6 unicast": {
            "routes": {
              "2001:4860:4860::8844/128": {
                "index": {
                  "1": {
                    "metric": 0,
                    "next_hop": "::",
                    "origin_codes": "i",
                    "status_codes": "*>",
                    "weight": 32768
                  }
                }
              },
              "2001:4860:4860::8888/128": {
                "index": {
                  "1": {
                    "metric": 0,
                    "next_hop": "::",
                    "origin_codes": "i",
                    "status_codes": "*>",
                    "weight": 32768
                  }
                }
              },
              "2001:DB8:FACE:101:ECD:E9FF:FE34:3A01": {
                "index": {
                  "1": {
                    "localpref": 0,
                    "next_hop": "0",
                    "origin_codes": "i",
                    "path": "64512",
                    "status_codes": "*",
                    "weight": 206618
                  }
                }
              },
              "2001:DB8:FACE:101:ECD:E9FF:FE4F:6801": {
                "index": {
                  "1": {
                    "localpref": 0,
                    "next_hop": "0",
                    "origin_codes": "i",
                    "path": "64512",
                    "status_codes": "*>",
                    "weight": 206618
                  }
                }
              },
              "::/0": {
                "index": {
                  "1": {
                    "metric": 0,
                    "next_hop": "::",
                    "origin_codes": "i",
                    "status_codes": "*>",
                    "weight": 32768
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

```
"stdout": "For address family: IPv4 Unicast\n\n\nFor address family: IPv6 Unicast\n\nBGP table version is 5, local router ID is 10.254.254.0\nStatus codes: s suppressed, d damped, h history, * valid, > best, i - internal, \n              r RIB-failure, S Stale, m multipath, b backup-path, f RT-Filter, \n              x best-external, a additional-path, c RIB-compressed, \n              t secondary path, \nOrigin codes: i - IGP, e - EGP, ? - incomplete\nRPKI validation codes: V valid, I invalid, N Not found\n\n     Network          Next Hop            Metric LocPrf Weight Path\n *>   ::/0             ::                       0         32768 i\n *>   2001:DB8:CAFE::/48\n                       2001:DB8:FACE:101:ECD:E9FF:FE4F:6801\n                                                0             0 206618 64512 i\n *                     2001:DB8:FACE:101:ECD:E9FF:FE34:3A01\n                                                0             0 206618 64512 i\n *>   2001:4860:4860::8844/128\n                       ::                       0         32768 i\n *>   2001:4860:4860::8888/128\n                       ::                       0         32768 i\n\nFor address family: IPv4 Multicast\n\n\nFor address family: L2VPN E-VPN\n\n\nFor address family: MVPNv4 Unicast"
```