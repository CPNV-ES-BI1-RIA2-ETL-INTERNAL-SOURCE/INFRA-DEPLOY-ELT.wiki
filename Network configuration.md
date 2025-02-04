## Routing tables
### Main (DMZ)

| DESTINATION | TARGET |
| ----------- | ------ |
| 0.0.0.0     | I-GW   |
| 10.0.0.0/16 | local  
### LAN-ETL

| DESTINATION | TARGET   |
| ----------- | -------- |
| 0.0.0.0     | 10.0.0.5 |
| 10.0.0.0/16 | local    |

### LAN-ELT

| DESTINATION | TARGET   |
| ----------- | -------- |
| 0.0.0.0     | 10.0.0.5 |
| 10.0.0.0/16 | local    |

## Security group rules (inbound - Only )
### ELT

| Type | (Protocol) | (Port range) | Source      | Allow/Deny | Description            |
| ---- | ---------- | ------------ | ----------- | ---------- | ---------------------- |
| SSH  |            |              | 10.0.0.5/32 | Allow      | SSH access from NatSrv |
### ETL

| Type | (Protocol) | (Port range) | Source      | Allow/Deny | Description            |
| ---- | ---------- | ------------ | ----------- | ---------- | ---------------------- |
| SSH  |            |              | 10.0.0.5/32 | Allow      | SSH access from NatSrv |
## Network ACL (VPC)

### Inbound

| Type        | (Protocol) | (Port range) | Source         | Allow/Deny | Description                          |
| ----------- | ---------- | ------------ | -------------- | ---------- | ------------------------------------ |
| SSH         |            |              | 193.5.240.9/32 | Allow      | SSH access  from CPNV                |
| All traffic | all        | all          | 0.0.0.0/0      | Deny       | Deny all unwanted traffic to the VPC |

### Outbound

| Type        | (Protocol) | (Port range) | Source    | Allow/Deny | Description |
| ----------- | ---------- | ------------ | --------- | ---------- | ----------- |
| All traffic | all        | all          | 0.0.0.0/0 | Allow      | (default)   |
| All traffic | all        | all          | 0.0.0.0/0 | Deny       | (default)   |
