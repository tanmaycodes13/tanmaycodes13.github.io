---
title: "HashiCorp Vault for Secrets Management: A Getting Started Guide"
date: "2026-07-27"
description: "How to set up and use HashiCorp Vault to manage secrets, with Docker Compose examples and application integration."
tags: ["security", "vault", "devops"]
---
# HashiCorp Vault for Secrets Management: A Getting Started Guide

If you’ve worked on a modern tech stack, you know that managing secrets—API keys, database credentials, etc.—is a pain point. Hardcoding secrets in code is a clear no-go (you don’t want your AWS credentials showing up in a public GitHub repo), but managing them securely and conveniently across environments is easier said than done.

This is where HashiCorp Vault shines. Vault is a tool for managing secrets centrally, with features like encryption-as-a-service, dynamic secrets, and detailed access control. The best part? You can get started quickly, even on your local machine.

In this guide, I’ll walk you through setting up Vault with Docker Compose, storing secrets, and integrating it with an application. By the end, you’ll have a functional local setup and a clear path to scaling it in production.

---

## Why Use HashiCorp Vault?

First, let’s nail down the problem. Why not just use environment variables, configuration management tools, or cloud-native secret managers? Here's why Vault stands out:

1. **Centralized Secret Management**: No more scattered secrets in `.env` files, CI/CD pipelines, or random encrypted blobs.
2. **Dynamic Secrets**: Vault can generate secrets on demand, like short-lived database credentials, meaning less risk of long-lived access.
3. **Access Policies**: Fine-grained access control ensures services only get the secrets they need.
4. **Auditing**: You know *who* accessed *what* and *when*.

If you’re running a serious application, Vault is a no-brainer.

---

## Setting Up Vault with Docker Compose

Let’s set up a local Vault server using Docker Compose. This is perfect for testing and development purposes.

### Step 1: Write a `docker-compose.yml` File

Here’s a simple `docker-compose.yml` to get Vault running:

```yaml
version: '3.8'

services:
  vault:
    image: vault:1.14.0 # Replace with the latest version
    container_name: vault-dev
    ports:
      - "8200:8200"
    environment:
      VAULT_DEV_ROOT_TOKEN_ID: "myroot" # Dev mode token
    command: "server -dev" # Dev mode for testing
    cap_add:
      - IPC_LOCK # Prevent Vault from being swapped out of memory
```

Save this file as `docker-compose.yml` and bring it up with:

```bash
docker-compose up -d
```

This starts a Vault server in dev mode. Dev mode is great for local testing but insecure for production because it uses a fixed root token (`myroot`) and stores data only in memory.

### Step 2: Verify the Setup

Check that Vault is running by visiting `http://localhost:8200`. You should see the Vault UI.

To interact with Vault via the CLI, export the root token:

```bash
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=myroot
```

Run a quick test:

```bash
vault status
```

You should see output confirming that Vault is unsealed and running.

---

## Storing and Retrieving Secrets

Now that Vault is running, let’s store and retrieve our first secret. We’ll use the key-value (KV) secrets engine, which comes enabled by default in dev mode.

### Step 1: Enable the KV Secrets Engine

In dev mode, the KV engine is already enabled at the `secret/` path. For non-dev setups, you’d enable it like this:

```bash
vault secrets enable -path=secret kv
```

### Step 2: Write a Secret

Store a secret (e.g., a database password):

```bash
vault kv put secret/db-pass username="admin" password="hunter2"
```

This stores a secret at the path `secret/db-pass`. You can include multiple key-value pairs in a single write.

### Step 3: Read the Secret

Retrieve the secret:

```bash
vault kv get secret/db-pass
```

You’ll see output like this:

```
====== Metadata ======
Key              Value
---              -----
created_time     2023-03-15T12:00:00.000Z
deletion_time    n/a
destroyed        false
version          1

====== Data ======
Key         Value
---         -----
password    hunter2
username    admin
```

To programmatically fetch just the value of `password`, use:

```bash
vault kv get -field=password secret/db-pass
```

---

## Integrating Vault with an Application

Let’s integrate Vault with a Python application. We’ll fetch the `password` for `db-pass` from Vault and use it in our app logic.

First, install the `hvac` library:

```bash
pip install hvac
```

Here’s a simple Python script:

```python
import hvac

# Connect to Vault
client = hvac.Client(url='http://127.0.0.1:8200', token='myroot')

# Read the secret
secret_path = 'secret/db-pass'
secret = client.secrets.kv.v2.read_secret_version(path=secret_path)

# Extract the data
username = secret['data']['data']['username']
password = secret['data']['data']['password']

print(f"Username: {username}")
print(f"Password: {password}")
```

Save this script as `app.py` and run it:

```bash
python app.py
```

You should see your `username` and `password` printed to the console.

---

## Tips and Gotchas

1. **Never Hardcode Tokens**: In production, use tools like Kubernetes’ `vault-agent` injector or AWS IAM roles to retrieve Vault tokens securely.

2. **Use Namespaces**: As your Vault setup grows, namespaces help isolate secrets for different teams or environments.

3. **Backup Your Data**: In dev mode, Vault stores everything in memory. For production, configure a backend like Consul or an integrated storage backend.

4. **Dynamic Secrets**: Take advantage of Vault’s ability to generate database credentials dynamically. It’s more secure than static passwords.

5. **Audit Logs**: Enable audit logging to track who accessed what.

---

## Actionable Takeaways

- Start with the Docker Compose setup to get familiar with Vault.
- Practice storing and retrieving secrets using the CLI and APIs.
- Set up a test application to integrate with Vault.
- Explore advanced features like dynamic secrets and access policies for production use.

Vault is a powerful tool, but like any security solution, it requires careful planning and configuration. Start small, experiment locally, and then scale your knowledge to tackle production-grade deployments. Good luck securing your stack!
