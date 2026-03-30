# GitLab Project Manage - Ansible Challenge

> [!NOTE]
> All code snippets and architecture patterns in this repository are provided as illustrative examples.

This repository contains the solution for the GitLab Project Manage automation challenge.
The solution includes an Ansible role (`gitlabproject_manage`) and a local Docker Compose environment to test all specified functionalities without relying on external infrastructure.

## Prerequisites

Before starting, ensure you have the following installed on your local machine:
- **Docker** and **Docker Compose**
- **Python 3.x**
- **Ansible** (>= 2.10)

### 1. Install Dependencies
It is highly recommended to use a Python virtual environment to isolate the required packages.

```bash
# 1. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 2. Install required pip packages
pip install -r requirements.txt

# 3. Install the required Ansible collection for GitLab
ansible-galaxy collection install community.general
```

## Testing Environments

You have two options to test the Ansible role:

### Option 1: Any External GitLab Instance
Update `base_gitlab_url` and `base_gitlab_token` in `playbook.yml` or pass them via `--extra-vars`.
*Note: For template import (`gitlabimp_c`), you still need the local mock Artifactory:*
```bash
docker-compose up -d artifactory-mock
```

### Option 2: Local Docker Compose (Recommended)
The provided `docker-compose.yml` provisions:
1. **GitLab CE** (`http://localhost:8080`)
2. **Nginx Mock Artifactory** (`http://localhost:8081`) serving `template.tar.gz`.

### 2. Start Services
```bash
docker-compose down -v && docker-compose up -d
```
*Note: GitLab CE may take 2-5 minutes to initialize. Monitor with `docker-compose logs -f gitlab`.*

### 3. Configure GitLab Credentials
Once GitLab is running:
1. Login to `http://localhost:8080` (User: `root`, Pass: `&%FZa4OC2$8GDi`).
   > [!IMPORTANT]
   > **Security Note**: Hardcoded credentials and tokens in this project are used strictly for demonstration purposes. In real-world production environments, sensitive information must be managed via secure methods such as **Ansible Vault**, **HashiCorp Vault**, or other Secrets Management systems.
2. Create a **Personal Access Token** with `api` scopes at `http://localhost:8080/-/profile/personal_access_tokens`.
3. Copy the token.

## Try It Yourself

### 4. Interactive Execution (User Prompt)
Run the command and select an action (1-5):
```bash
ansible-playbook playbook.yml
```
```text
Select GitLab Action:
1: Create Project [project_name]
2: Update Project Visibility (Public)
3: Delete Project
4: List Projects
5: Import Template from Artifactory
 [4]:
```

## Role Configuration (Available Variables)

The role `gitlabproject_manage` supports the following variables (can be passed via `--extra-vars`):

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `playbook_action` | **Mandatory** | `gitlabprj_cud`, `gitlabimp_c`, or `gitlabprjlist_get` |
| `gitlab_url` | `http://localhost:8080` | URL of the GitLab instance |
| `gitlab_token` | **Mandatory** | Personal Access Token (PAT) |
| `project_name` | `ansible-demo-project` | Name of the project to manage |
| `project_state` | `present` | Target state (`present` or `absent`) |
| `project_visibility` | `private` | Visibility level (`private`, `internal`, `public`) |
| `project_merge_method` | `merge` | Merge strategy (`merge`, `rebase_merge`, `ff`) |
| `artifactory_url` | `http://localhost:8081` | URL for template downloads |
| `project_template` | `template.tar.gz` | Name of the template archive to import |
| `gitlab_validate_certs`| `false` | Whether to validate SSL certificates |

---

## Clean Up
```bash
docker-compose down -v
```

## Developer Documentation
For details on how to extend this role or reference official API documentation, see the [Developer Guide](DEVELOPER_GUIDE.md).
