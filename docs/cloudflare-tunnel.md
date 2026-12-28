# Cloudflare Tunnel Routing for Multiple go2rtc Instances

Sentinel can use more than one go2rtc server.

## Home Assistant go2rtc

The Home Assistant built-in go2rtc serves the NVR cameras.

```
Sentinel
    │
    ▼
http://192.168.1.252:1984
    │
    ▼
HA go2rtc
    │
    ├── cam0_main
    ├── cam0_sub
    ├── cam1_main
    └── ...
```

This instance is also published through:

```
https://go2rtc.mannikko.cc
```

and is used by the default Sentinel configuration.

## Sentinel go2rtc

Standalone RTSP cameras (such as Reolink or Tapo) can use a separate go2rtc instance running on the Sentinel host.

```
Sentinel
    │
    ▼
http://127.0.0.1:1984
    │
    ▼
Sentinel go2rtc
    │
    ├── bird_feeder_main
    ├── bird_feeder_sub
    └── ...
```

Camera-specific configuration overrides the default:

```yaml
go2rtc_url: http://127.0.0.1:1984
go2rtc_stream_url: https://sentinel-go2rtc.mannikko.cc
```

## Cloudflare Tunnel

The important detail is that **Cloudflare Access applications do not define where traffic goes**.

The destination is configured under:

```
Cloudflare Zero Trust
    → Networks
    → Tunnels
    → Routes
```

Each hostname must have a route to the correct origin server.

Example:

| Public hostname | Origin |
|-----------------|--------|
| `go2rtc.mannikko.cc` | `http://192.168.1.252:1984` (HA go2rtc) |
| `sentinel-go2rtc.mannikko.cc` | `http://192.168.1.13:1984` (Sentinel go2rtc) |

Without the route, Cloudflare may return a 404 even if the Access application exists.

## Lesson learned

When recreating a hostname, don't forget to recreate **both**:

1. The Access application (authentication).
2. The Tunnel Route (destination/origin).

The Access application protects the service; the Tunnel Route tells Cloudflare where the service actually lives.
