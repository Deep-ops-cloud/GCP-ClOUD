# GCP-ClOUD

<img width="1437" height="764" alt="Screenshot 2026-03-09 at 11 47 24 AM" src="https://github.com/user-attachments/assets/e7eead36-23f2-4b6e-a39d-2e303cc2ef6b" />

SCENARIO-1:
  CREATED VPC WITH 10.0.0.0/16 CIDR BLOCK WITH DEFAULT FIREWALL RULES WHICH DEFAULT DENY INGRESS INTO SUBNET AND CREATED VM ON EACH SUBNET.
 
  VPC CONFIGURATION:
  Input name of the VPC, configure subnet with the range of ip's and 
  <img width="1340" height="762" alt="Screenshot 2026-03-10 at 7 24 06 PM" src="https://github.com/user-attachments/assets/1e6dde9d-53ca-4fbc-8348-762490862b62" />
  Select the flow logs ON and Private Google Access ON which we use to connect all other services privetely.
<img width="1512" height="755" alt="Screenshot 2026-03-10 at 7 26 45 PM" src="https://github.com/user-attachments/assets/58a97f5f-406d-4f36-b6f5-d77ba7e07f11" />
By Default VPc's Firewall Rules allow-custom,allow-icmp,allow-ssh are not enabled only Default egress is allowed and ingress is not allowed.
<img width="1506" height="739" alt="Screenshot 2026-03-10 at 7 28 11 PM" src="https://github.com/user-attachments/assets/5d376a4e-a0dd-4331-aa3e-2aa0132e9a3e" />
Create each VM's in each subnet which doesnt have ssh or icmp access.
configure the firewall rules to allow ssh and icmp protocol,after creating the firewall rules we cban ping both the vm's.
<img width="886" height="33" alt="Screenshot 2026-03-10 at 7 33 48 PM" src="https://github.com/user-attachments/assets/d75d8dc2-c885-4501-b062-a4078ebb9c1b" />


VPC-PEERING:
Create an another vpc VPC-B and do VPC Peering with the VPC-A, we need to create VPC-peering for both the VPC's.

<img width="1271" height="216" alt="Screenshot 2026-03-10 at 8 10 23 PM" src="https://github.com/user-attachments/assets/32f6ba3b-11ef-465b-9c1a-020a19debbd4" />

<img width="1343" height="835" alt="Screenshot 2026-03-10 at 8 11 39 PM" src="https://github.com/user-attachments/assets/f4393c7a-16fb-48c9-9085-2f30066c18be" />
