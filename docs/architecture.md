
This tool creates isolated virtual networks using namspaces.

## Hard Problems
### 1. State Consistency (desired vs actual)
- problem: The gap between desired state and actual state
- Approach: Reconcile pattern (k8s)
- Open questions:
    - When to reconcile?
        rebooting and API request from client
    - How to detect drift?
        make the DB state as correct and make actual state as DB state.

### 2. VPC isolation and CIDR handling
- Decision: Allow overlapping CIDR for each VPC.
- How: Pre VPC netns + NAT

### 3. IP address Management
- Decision: Disallow overlapping IP address in a VPC.
- Approach:
    Store IP address information(used) and detect conflict when API request comes

### 4. Concurrency control
- Approach:
    mutex lock for per VPC
    DB lock

### 5. Idempotency implementation
- DELETE: tolerant to non-existence
- CREATE: unique constraint + 409 error


## reference



## Network Components

1. Linux Bridge - L2 connectivity
2. Linux Router - L3 connectivity
3. veth - Virtual network interfaces
4. namespace - network isolation

## Software Components

1. VPC Manage - Manage subnet creation/deletion
2. Network Backend - Configure Linux networking




 - Kubernetes の controller pattern（desired state ↔ actual state を reconcile する）                                                                                    
  - Terraform の plan/apply（宣言的に望ましい状態を記述、差分適用）                                                                                                         
  - Docker の libnetwork（まさに同じことをやっている