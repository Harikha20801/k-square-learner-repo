# Day 3 field report: ClaimDesk's server, built from code

Copy this template, fill it in with your own words, and hand it in as `days/day-03/report.md` in your fork.

A field report is what an FDE leaves with the client's team after a piece of work. Write it for Ramesh's team at Meridian Mutual. They know their business and their systems, but they did not watch you work.

**Rules:**

- Every number and plan line comes from your own terminal.
- Never include your internet address, passwords, or the contents of `terraform.tfvars` or `terraform.tfstate`.
- Plain words first. Explain a technical term the first time you use it.
- You may use AI to check your understanding. You must be able to explain every sentence without it.

---

# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh (4 to 6 lines)

Yes—we proved that another engineer can rebuild ClaimDesk's entire setup from scratch in **1 minute and 16 seconds** using only our Infrastructure as Code files (blueprint files written in code that automatically build cloud servers and networks) plus their own local settings file. Only someone connecting from the approved office internet address can open the server, because our virtual firewall blocks all other traffic by default. When a test rule opened the web port to the public internet, Terraform (the automation tool that checks and builds our cloud setup) caught the change immediately and locked it back down. One important detail for Meridian's team: rebuilding from code brings back the server and empty file storage, not customer claim records saved on the server's local hard drive.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:** `Plan: 1 to add, 0 to change, 0 to destroy.`
- **Why it matters to Meridian:** Customer damage photos now go into a private **Amazon S3 bucket** (durable cloud file storage that lives separately from the application server) defined in code, rather than onto the server's local hard drive. Because Terraform tracks what already exists, it added the new storage bucket without touching or rebuilding the running server. For Meridian Mutual, keeping files in cloud storage means claim photos remain safe, automatically backed up across data centers, and accessible even if the server crashes or gets replaced.

### Job B: somebody left the door open

- **What `terraform plan` showed me (one or two lines):** It flagged a modification (`~`) on `aws_security_group.door` (our virtual firewall) with a minus sign (`-`) next to `0.0.0.0/0` (public internet access on web port 80) and printed `Plan: 0 to add, 1 to change, 0 to destroy.` This caught **drift**—a mismatch where someone changed the live cloud setup by hand so it no longer matched our code blueprint.
- **What I would ask before closing the door at a real client:** Before running `terraform apply` to close an unexpected port at a live client, I would check cloud audit logs and ask the engineering team *who* opened it and *why*. If an on-call engineer opened that port during an active emergency or to support a live partner connection, shutting it immediately could cause an outage. If the open port is actually required, the right fix is to add it to our code blueprint so Terraform keeps it open cleanly.

### Job C: the handover test

- **How long the rebuild took:** `1m15.818s` (about 1 minute and 16 seconds) for Terraform to create all 3 cloud resources from a fresh folder, plus roughly 5 minutes for the server's startup script to finish installing software and launching ClaimDesk.
- **What came back, and what did not:** Using a clean copy of the repository plus our local `storage.tf` file, the entire infrastructure came back automatically—the virtual server, the virtual firewall rules, an empty S3 bucket for claim documents, and the working ClaimDesk API. What did **not** come back were the test claims entered earlier (`GET /claims` returned an empty list, `[]`), proving that code rebuilds the environment, not user data stored inside a deleted server's disk.

## 3. One risk I see

Right now, ClaimDesk stores its claims database on the virtual server's local disk instead of in a separate database service. We saw how risky this is during the handover rebuild—and again in Job D, where changing a single environment label (`app_env = "demo"`) forced Terraform to queue the entire server for deletion and replacement (`Plan: 1 to add, 0 to change, 1 to destroy.`), including wiping its attached disk volume. At Meridian Mutual, losing live policyholder claims during a routine software update or server replacement would cause serious service disruption and compliance issues. Before going live, I would check where the application writes its database records, move them to a separate **managed database** (a dedicated external database service like Amazon RDS that survives server replacements), and enable automated daily backups.

## 4. How I used AI

- **The most useful question I asked, and what I learned:** I asked what drift is, why it happens in real companies, and when closing an open firewall port right away could be the wrong move. I learned that manual emergency fixes ("ClickOps") are common during late-night incidents, and blindly reverting them without checking first can undo an active fix or cut off real customer traffic.
- **One thing the AI told me that I checked in my own terminal, and what I found:** In Job D, the AI explained that changing `app_env` alters the server's **boot script** (`user_data`—setup instructions that only run once when a new server starts up), which forces Terraform to destroy and rebuild the whole server (`-/+`) rather than update it in place. I verified this in my terminal by adding `app_env = "demo"` and running `terraform plan`, confirming `Plan: 1 to add, 0 to change, 1 to destroy.` with the server's disk marked for deletion; I then removed the line and ran `terraform plan` again to verify `No changes.`

## 5. One problem I hit

When I first ran the AWS CLI command in Job B to open port 80, I hit an `InvalidGroup.NotFound` error saying the security group did not exist. This happened because of a region mismatch: my Terraform configuration in `main.tf` defaulted to the Mumbai data center (`ap-south-1`), while my AWS CLI was configured for Ohio (`us-east-2`), so the CLI searched the wrong region. I fixed it by running `terraform destroy` to clean up the Mumbai resources, updating the region in `main.tf` to `us-east-2` so both tools matched, and re-running `terraform apply` to build everything cleanly in Ohio.