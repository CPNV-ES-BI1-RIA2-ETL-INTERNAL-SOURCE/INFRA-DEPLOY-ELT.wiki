## Routing tables
### DMZ

| DESTINATION | TARGET |
| ----------- | ------ |
| 0.0.0.0     | I-GW   |
| [VPC_CIDR]  | local  
### Private subnets

| DESTINATION | TARGET           |
| ----------- | ---------------- |
| 0.0.0.0     | [NAT_PRIVATE_IP] |
| [VPC_CIDR]  | local            |


## Security group rules (inbound - Only )
> All traffic is authorized in egress.
### Public subnet

| Type | (Protocol) | (Port range) | Source                   | Allow/Deny | Description                             |
| ---- | ---------- | ------------ | ------------------------ | ---------- | --------------------------------------- |
| All  | all        |              | all private subnets CIDR | Allow      | Access from private subnets (to go out) |

### Private subnets

| Type  | (Protocol) | (Port range) | Source           | Allow/Deny | Description                                      |
| ----- | ---------- | ------------ | ---------------- | ---------- | ------------------------------------------------ |
| SSH   | TCP        | 22           | [NAT_PRIVATE_IP] | Allow      | SSH access from the nat server                   |
| HTTP  | TCP        | 80           | 0.0.0.0/0        | Allow      | HTTP access from the nat server (reverse proxy)  |
| HTTPS | TCP        | 443          | 0.0.0.0/0        | Allow      | HTTPS access from the nat server (reverse proxy) |
