# ageres210784/network_exporter

An Ansible role which installs and configures [network_exporter] on docker container.

This exporter gathers either ICMP, MTR, TCP Port or HTTP Get stats and exports them via HTTP for Prometheus consumption.

### Key Functions and Metrics

The exporter performs active network checks and provides metrics for:

    icmp (Ping):
      - Round-Trip Time (RTT) in seconds
      - Packet Loss Ratio

    mtr (My Traceroute):
      - Round-Trip Time (RTT) in seconds per hop

    tcp (TCP Connect):
      - TCP Connection Time in seconds

    http_get (HTTP/HTTPS Request):
      - HTTP Response Time in seconds
      - HTTP Status Code

### Architecture and Operating Principle

- File-based Configuration: Monitoring targets are defined in a YAML configuration file, specifying the check type (icmp, mtr, tcp, http_get), target, and schedule.
- Scheduled Checks: The exporter runs each defined check asynchronously and independently based on its own interval schedule.
- Concurrent Execution: All checks are executed concurrently (in parallel) to improve efficiency.
- Result Caching & Exposure: The results of the checks are cached and then exposed via a HTTP endpoint (/metrics) in the Prometheus format, ready to be scraped.

For vore information see [original exporter repo](https://github.com/syepes/network_exporter)
## Requirements

Ansible 2.8+

## Role Variables

You can see all vars in `defaults/main.yml` vars file.

## Dependencies

None

## Example Playbook

```yaml
- name: Ensure network_exporter
  hosts: exporters
  remote_user: root

  roles:
- - ageres210784.network_exporter
```

## License

Apache 2.0

## Author Information

[Original exporter repo](https://github.com/syepes/network_exporter)

This role was created by [Sergey Evseev](https://github.com/Ageres210784).
