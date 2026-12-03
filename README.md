# Week 11 Homework. Terraform on AWS

I did both labs in AWS CloudShell in eu-central-1 (Frankfurt). CloudShell is already logged in to my account, so I didn't copy any access keys anywhere. I used Terraform 1.17.2 and made a new SSH key just for this lab. SSH was open only for the CloudShell IP, not for the whole internet.

All terminal output is saved in the `evidence` folder of each lab. Times are in UTC. In the saved plans I hid the public key, because keys shouldn't be in the repo.

## Part A. One VM

### Task 1. Provision

I copied `terraform.tfvars.example` to `terraform.tfvars` and set the region and the key path. Then I ran `init`, `validate`, `plan` and `apply`. The plan says `Plan: 3 to add, 0 to change, 0 to destroy` ([plan-1.txt](aws-free-tier-vm/evidence/plan-1.txt)).

It creates three things. `aws_key_pair.this` uploads my public key, so AWS can put it on the VM. `aws_security_group.vm` is the firewall, port 22 is open for my IP and port 80 for everyone. `aws_instance.vm` is the VM itself, a t3.micro with Ubuntu and a startup script that installs nginx.

The `data` blocks for the VPC, subnets and AMI only read things from AWS and create nothing, that's why they are not counted.

`(known after apply)` means Terraform can't know the value yet, because AWS creates it only when the resource really exists. The public IP is one of them, since AWS picks a free IP from its pool at the moment the VM starts.

### Task 2. The VM works

About a minute after apply, curl on `web_url` returned `Hello from Terraform!` ([task2-curl.txt](aws-free-tier-vm/evidence/task2-curl.txt)). Then I logged in with `ssh_command` and `systemctl is-active nginx` said `active` ([task2-ssh.txt](aws-free-tier-vm/evidence/task2-ssh.txt)). The hostname on the page and on the VM is the same, ip-172-31-27-174, so the page really comes from this VM.

### Task 3. Idempotency and two kinds of change

Right after apply I ran `plan` again and got `No changes. Your infrastructure matches the configuration.` ([plan-2.txt](aws-free-tier-vm/evidence/plan-2.txt)). So running Terraform twice is safe, it only changes what is different.

Then I added the tag `Owner = "Yaroslav Kalinichenko"`. The plan showed `~ update in-place` ([plan-tag.txt](aws-free-tier-vm/evidence/plan-tag.txt)) and I applied it.

After that I changed the text in `user_data` to `Hello from Yaroslav!`. With the original code the plan still showed `~` and not `-/+` ([plan-userdata-noflag.txt](aws-free-tier-vm/evidence/plan-userdata-noflag.txt)). That's because newer versions of the AWS provider handle a `user_data` change by stopping and starting the VM. The page wouldn't change anyway, because the startup script runs only on the first boot. So I added `user_data_replace_on_change = true`. Then the plan showed `-/+ destroy and then create replacement` and `# forces replacement` next to `user_data` ([plan-userdata.txt](aws-free-tier-vm/evidence/plan-userdata.txt)). After apply the old VM was destroyed and a new one came up with a new IP, 3.76.213.174, showing `Hello from Yaroslav!` ([task3-new-page.txt](aws-free-tier-vm/evidence/task3-new-page.txt)).

The tag was `~` because AWS can change tags on a running VM, so it stays the same VM with the same IP. The `user_data` change was `-/+` because the new script only works on a new VM, so Terraform deletes the old one and creates a new one. On a production database `-/+` would mean losing the server with its data and having downtime, so a plan like that has to be stopped and checked before anyone types yes.

### Task 4. Destroy

`terraform destroy` ended with `Destroy complete! Resources: 3 destroyed.` ([destroy.txt](aws-free-tier-vm/evidence/destroy.txt)). After that `terraform state list` printed nothing ([state-list-empty.txt](aws-free-tier-vm/evidence/state-list-empty.txt)) and the AWS CLI found no running instances ([aws-check-a.txt](aws-free-tier-vm/evidence/aws-check-a.txt)). In the EC2 console both VMs from this part are Terminated ([ec2-console-after-destroy.jpg](aws-free-tier-vm/evidence/ec2-console-after-destroy.jpg)).

## Part B. Three VMs behind a load balancer

I started this part only after Part A was fully destroyed.

### Task 5. Provision

The plan showed `Plan: 12 to add, 0 to change, 0 to destroy` ([plan-alb.txt](aws-alb-3vms/evidence/plan-alb.txt)). That's 3 VMs, 3 target group attachments, the load balancer, the target group, the listener, 2 security groups and the key pair. Apply finished at 01:49:35. The `vm_availability_zones` output shows eu-central-1a, 1c and 1b, so every VM is in a different zone ([outputs-b.txt](aws-alb-3vms/evidence/outputs-b.txt)).

`count = 3` makes three copies of one resource block. Terraform keeps them as a list, so every copy gets its position as the address, `[0]`, `[1]` and `[2]`. If I lower count to 2, Terraform always removes the last one, `[2]`. If `[0]` is removed from the middle of a list, everything shifts, `[1]` becomes `[0]` and `[2]` becomes `[1]`. Since `count.index` is used in the page text, the tag and the subnet, Terraform would then change VMs that didn't really change. If `[0]` is just deleted in the console, `[1]` and `[2]` stay as they are and the next apply creates `[0]` again. `for_each` with fixed keys avoids this shifting.

### Task 6. The load balancer balances

The first 200 from the ALB came at 01:50:12, 37 seconds after apply ([task6-wait.txt](aws-alb-3vms/evidence/task6-wait.txt)). At first only VM #1 answered, the other two hadn't passed their health checks yet ([task6-rotation-early.txt](aws-alb-3vms/evidence/task6-rotation-early.txt)). By 01:51:33 all three were healthy, about two minutes after apply ([target-health-before.txt](aws-alb-3vms/evidence/target-health-before.txt)). After that nine requests gave VM #0, #0, #1, #0, #2, #2, #2, #0, #1 ([task6-rotation.txt](aws-alb-3vms/evidence/task6-rotation.txt)). The order isn't a strict round robin, because the ALB has a node in every zone and each request can land on a different node.

### Task 7. Security groups and failover

curl straight to VM #0 on port 80 timed out after 5 seconds ([task7-direct-timeout.txt](aws-alb-3vms/evidence/task7-direct-timeout.txt)). Port 80 on the VMs only accepts traffic from the ALB security group, so my request just gets dropped. SSH to the same VM still works, because port 22 is open for my IP.

On VM #0 I ran `sudo systemctl stop nginx` at 01:52:22 ([task7-ssh-stop.txt](aws-alb-3vms/evidence/task7-ssh-stop.txt)). One loop called the ALB every 2 seconds ([task7-failover.txt](aws-alb-3vms/evidence/task7-failover.txt)) and another one saved the target health every 5 seconds ([task7-target-health.txt](aws-alb-3vms/evidence/task7-target-health.txt)). For about 26 seconds some requests got 502, at 01:52:27, 01:52:29, 01:52:37, 01:52:44 and the last one at 01:52:48. At 01:52:52 VM #0 was `unhealthy` with `Target.FailedHealthChecks`, and from then on only VM #1 and VM #2 answered, with no errors.

At 01:53:43 I started nginx again ([task7-ssh-start.txt](aws-alb-3vms/evidence/task7-ssh-start.txt)). At 01:54:07 VM #0 was `healthy` and at 01:54:08 it answered again.

The health check sends `GET /` to every VM every 15 seconds. After 2 failed checks in a row a VM is taken out, after 2 good ones it comes back. So it took about 30 seconds both ways and nobody touched the load balancer. The 502 errors happened inside that window, because the ALB still sent some requests to VM #0 where nginx was already stopped. Without a load balancer users would go straight to the dead VM and get errors until someone notices, fixes the server or points DNS to another IP, and a DNS change also takes time to reach everyone.

### Destroy

`terraform destroy` ended with `Destroy complete! Resources: 12 destroyed.` ([destroy-alb.txt](aws-alb-3vms/evidence/destroy-alb.txt)). After that there were no instances, load balancers or target groups left ([aws-check-b.txt](aws-alb-3vms/evidence/aws-check-b.txt)).

## What is in this repo

`aws-free-tier-vm` and `aws-alb-3vms` have the Terraform files from the course repo and an `evidence` folder with all the output. The only file I changed is `aws-free-tier-vm/main.tf`, it has the Owner tag, the new page text and `user_data_replace_on_change` ([main.tf.diff](aws-free-tier-vm/evidence/main.tf.diff)). State files, tfvars and SSH keys are not in the repo.
