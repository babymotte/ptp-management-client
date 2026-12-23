# ptp-management-client

[![crates.io](https://img.shields.io/crates/v/ptp-management-client.svg)](https://crates.io/crates/ptp-management-client)
[![docs.rs](https://docs.rs/ptp-management-client/badge.svg)](https://docs.rs/ptp-management-client)
[![CI](https://github.com/babymotte/ptp-management-client/actions/workflows/test.yml/badge.svg)](https://github.com/babymotte/ptp-management-client/actions/workflows/test.yml)

A Rust client for the PTP (IEEE 1588) management interface of [linuxptp](https://linuxptp.sourceforge.net/)'s `ptp4l`. It talks to `ptp4l` over its Unix domain management socket, the same way `pmc -u` does, and returns typed data sets: the state of the local clock, its offset from the master, the current grandmaster and the state of every port.

It was written to monitor the PTP state of network interface hardware clocks (PHCs) in [aes67-rs](https://github.com/babymotte/aes67-vsc), but works for any application that needs to know what `ptp4l` is doing without parsing `pmc` output.

## Features

- `GET` requests for the data sets you need to monitor PTP synchronization:

  | Data set | Method | Type |
  |---|---|---|
  | `DEFAULT_DATA_SET` | `default_data_set()` | `DefaultDataSet` |
  | `CURRENT_DATA_SET` | `current_data_set()` | `CurrentDataSet` |
  | `PARENT_DATA_SET` | `parent_data_set()` | `ParentDataSet` |
  | `TIME_STATUS_NP` | `time_status()` | `TimeStatus` |
  | `PORT_DATA_SET` (all ports) | `port_data_sets()` | `Vec<PortDataSet>` |
  | `PORT_PROPERTIES_NP` (all ports) | `port_properties()` | `Vec<PortProperties>` |

- Detects the PTP domain `ptp4l` runs on (`ptp4l` silently ignores requests for any other domain), or uses a domain you give it.
- Binds its own socket in the abstract namespace, so it needs no writable directory and leaves no socket files behind.
- `get_raw()` sends a `GET` for any management ID and returns the raw TLV data, for data sets this crate does not parse. The message encoder and decoder (`encode_get`, `decode_response`) are public too.
- Errors returned by `ptp4l` are reported with their management error code and name.
- Small: one dependency (`thiserror`), no unsafe code, no async runtime.

## Requirements

- Linux (the client uses Linux abstract Unix sockets)
- A running `ptp4l` from linuxptp
- Rust 1.85 or later (edition 2024)

## Installation

```sh
cargo add ptp-management-client
```

## Usage

```rust,no_run
use ptp_management_client::{Client, DEFAULT_RO_SOCKET};

fn main() -> ptp_management_client::Result<()> {
    // connects and discovers the PTP domain ptp4l is running on
    let mut client = Client::connect(DEFAULT_RO_SOCKET)?;

    let current = client.current_data_set()?;
    let parent = client.parent_data_set()?;
    println!(
        "domain {}: offset {} ns, path delay {} ns, grandmaster {}",
        client.domain(),
        current.offset_from_master_ns,
        current.mean_path_delay_ns,
        parent.grandmaster_identity,
    );

    for port in client.port_data_sets()? {
        println!("port {}: {:?}", port.port_identity.port_number, port.port_state);
    }

    Ok(())
}
```

If you already know the domain, `Client::connect_with_domain(path, domain)` skips the discovery. Each request waits up to 500 ms for responses by default; change this with `set_timeout()`.

### Read-only and read-write sockets

`ptp4l` offers two management sockets:

| Socket | Default path | Access |
|---|---|---|
| read-write | `/var/run/ptp4l` (`DEFAULT_RW_SOCKET`) | root only |
| read-only | `/var/run/ptp4lro` (`DEFAULT_RO_SOCKET`) | everyone |

All `GET` requests work on both, except for some linuxptp specific data sets such as `PORT_PROPERTIES_NP`, which `ptp4l` only answers on the read-write socket. On the read-only socket such a request returns an error for which `Error::is_not_supported()` is true:

```rust,no_run
# use ptp_management_client::{Client, DEFAULT_RO_SOCKET};
# let mut client = Client::connect(DEFAULT_RO_SOCKET).unwrap();
match client.port_properties() {
    Ok(ports) => println!("{ports:?}"),
    Err(e) if e.is_not_supported() => println!("not available on this socket"),
    Err(e) => return Err(e),
}
# Ok::<(), ptp_management_client::Error>(())
```

The socket paths are set in `ptp4l`'s configuration with `uds_address` and `uds_ro_address`. When running one `ptp4l` instance per network interface, give each instance its own paths, e.g. `/run/ptp4lro-eth0`.

### Blocking

The client is blocking: every request waits for the responses of `ptp4l` or for the timeout. In async code, run it on a dedicated thread or in a blocking task (e.g. `tokio::task::spawn_blocking`). Requests take `&mut self`, so use one `Client` per thread.

## Testing

```sh
cargo test
```

The unit tests decode responses captured from a real `ptp4l`. An additional test queries a running `ptp4l`; it is ignored by default:

```sh
AES67_TEST_PTP4L_SOCKET=/var/run/ptp4lro cargo test -- --ignored
```

## License

Licensed under the [GNU Affero General Public License v3.0 or later](LICENSE).
