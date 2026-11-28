# Requirements

## Goal

Build a light weight VPC(virtual private cloud) on a single Linux host using Go.

## Functional Requirements.

version1

1. create/delete VPC
2. create/delete subnets
3. user can designate ip address for each subnet(IP address)/vpc(CIDR)
4. hosts in a subnet can communicate with each other
5. hosts in different subnets in same VPC can communicate with each other
6. create virtual hosts in subnets and allow them to run applications such as web server
7. Enable outbound internet connectivity from virtual hosts and drop unsolicited inbound traffic
8. isolate different VPC network
9. can capture traffic logs in/out of vpc
10. user can operate above operation via REST API
11. user can see the detail of vpc via API.
12. create route table and manage routing(automatically).
13. Multiple VPCs can habe overlapping CIDR ranges.

## Non-Functional Requirements

1. DELETE operations are idempotent
   CREATE operation enforce uniqueness
2. all mutation operations are atomic
3. Provide useful error messages
4. Provide IP address conflicts check
5. the state persist after reboot
6. Scale targets (single host)
    - up to 20 VPCs
    - up to 10 subnets per VPC
    - up to 100 hosts per subnet
7. Observability
    - Structured JSON logs with request_id correlation
    - Audit log for all mutation operation
    - Expose Prometheus metrics at /metrics
8. Resource names are unique within their scope

## Out of Scope (version 1)
1. Multi-host networking
2. VXLAN and EVPN
3. eBPF-based packet processing
4. Inbound internet access to virtual hosts

