# Docker Container Security Hardening

## 1. Overview

As part of the DevSecOps Employee Management project, Docker container security hardening was implemented to reduce unnecessary privileges and restrict filesystem write access.

The following security controls were implemented:

- Run the application as a non-root user.
- Enable a read-only root filesystem.
- Configure writable temporary storage using `tmpfs`.
- Restrict temporary storage mount capabilities.
- Verify application functionality after applying security controls.

## 2. Non-root Container Execution

### Implementation

The following instructions were added to the Dockerfile:

```dockerfile
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

USER appuser
```

### Why is this important?

By default, containers may run processes as root unless a different user is specified.

Running the application as a dedicated non-root user follows the principle of least privilege.

If an application is compromised, this reduces the privileges available to the process.

### Verification

```bash
sudo docker exec employee-api whoami
```

Expected output:

```text
appuser
```

## 3. Read-only Root Filesystem

### Implementation

The following configuration was added to the application service in `docker-compose.yml`:

```yaml
read_only: true
```

### Why is this important?

A normal container has a writable container filesystem layer.

Enabling `read_only: true` prevents processes from modifying the container's root filesystem.

This reduces unnecessary write access and helps limit certain post-compromise activities.

## 4. Configure Temporary Writable Storage

Some applications and libraries require temporary storage.

A read-only root filesystem can prevent these temporary file operations unless a writable location is provided.

To address this, `/tmp` was configured as a `tmpfs` mount.

### Implementation

```yaml
tmpfs:
  - /tmp:rw,nosuid,size=64m,mode=1777
```

### Explanation

| Option | Purpose |
|---|---|
| `tmpfs` | Creates temporary memory-backed storage |
| `rw` | Allows read and write operations |
| `nosuid` | Disables set-user-ID behavior |
| `size=64m` | Limits temporary storage to 64 MiB |
| `mode=1777` | Allows users to create temporary files |

The running container's mount inspection also reported `nodev` and `noexec`.

These options restrict device-file interpretation and execution from the temporary mount.

## 5. Application Docker Compose Configuration

The relevant application service configuration:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: employee-api
    ports:
      - "8000:8000"
    env_file:
      - .env
    environment:
      DB_HOST: db
      DB_PORT: "5432"
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /tmp:rw,nosuid,size=64m,mode=1777
    command: >
      sh -c "python init_db.py &&
             uvicorn app.main:app --host 0.0.0.0 --port 8000"
```

### PostgreSQL persistent storage

The database uses a named Docker volume:

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

This separates database persistence from the application container's writable filesystem.

**Important:** The application container's read-only root filesystem does not make the PostgreSQL data volume read-only.

The application can still perform database operations through its connection to PostgreSQL.

## 6. Verification and Testing

After implementing the security configurations, the running container was tested.

### Test 1: Verify read-only root filesystem

Command:

```bash
sudo docker inspect employee-api \
  --format='ReadonlyRootfs: {{.HostConfig.ReadonlyRootfs}}'
```

Actual output:

```text
ReadonlyRootfs: true
```

Result: Passed.

The application container's root filesystem is read-only.

### Test 2: Verify tmpfs configuration

Command:

```bash
sudo docker inspect employee-api \
  --format='{{json .HostConfig.Tmpfs}}'
```

Actual output:

```json
{"/tmp":"rw,nosuid,size=64m,mode=1777"}
```

Result: Passed.

Docker has configured `/tmp` as writable temporary storage.

### Test 3: Verify actual tmpfs mount

Command:

```bash
sudo docker exec employee-api sh -c 'mount | grep " on /tmp "'
```

Actual output:

```text
tmpfs on /tmp type tmpfs (rw,nosuid,nodev,noexec,relatime,size=65536k)
```

Result: Passed.

This confirms that `/tmp` is mounted as a separate temporary filesystem inside the running container.

### Test 4: Verify temporary file creation

Command:

```bash
sudo docker exec employee-api sh -c \
'touch /tmp/docker-security-test && ls -l /tmp/docker-security-test'
```

Actual output:

```text
-rw-r--r-- 1 appuser appgroup 0 ... /tmp/docker-security-test
```

Result: Passed.

The application user successfully created a temporary file.

### Test 5: Verify application health

Command:

```bash
curl -i http://localhost:8000/health
```

Actual output:

```text
HTTP/1.1 200 OK

{"status":"healthy","application":"employee-management-api"}
```

Result: Passed.

The application remained healthy after security hardening.

### Test 6: Verify database read operation

Command:

```bash
curl -i http://localhost:8000/employees
```

Actual output:

```text
HTTP/1.1 200 OK

[{"id":2,"name":"Persistence Test","email":"persistence.test@example.com","department":"DevOps","salary":45000.0}]
```

Result: Passed.

The application successfully retrieved existing employee records from PostgreSQL.

### Test 7: Verify database write operation

Command:

```bash
curl -i -X POST http://localhost:8000/employees \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Docker Security Test",
    "email": "docker.security.test@example.com",
    "department": "DevOps",
    "salary": 45000
  }'
```

Actual output:

```text
HTTP/1.1 201 Created

{"id":3,"name":"Docker Security Test","email":"docker.security.test@example.com","department":"DevOps","salary":45000.0}
```

Result: Passed.

The application successfully inserted a new employee record into PostgreSQL.

This demonstrates that a read-only application filesystem does not prevent the application from writing to its separate database service.

### Test 8: Verify read-after-write

Command:

```bash
curl -i http://localhost:8000/employees
```

Result: Passed.

The newly created employee with ID 3 appeared in the GET response.

### Test 9: Delete the temporary test record

Command:

```bash
curl -i -X DELETE http://localhost:8000/employees/3
```

Actual output:

```text
HTTP/1.1 200 OK

{"message":"Employee deleted successfully"}
```

Result: Passed.

The temporary test employee was successfully deleted.

### Test 10: Final database verification

Command:

```bash
curl -i http://localhost:8000/employees
```

Result: Passed.

The original employee record with ID 2 remained available, and the temporary test record with ID 3 was no longer present.

## 7. Final Security Verification Summary

| Security control or test | Result |
|---|---|
| Non-root application execution | Passed |
| Read-only root filesystem | Passed |
| Writable `/tmp` tmpfs | Passed |
| Temporary file creation | Passed |
| Application health endpoint | Passed |
| Employee GET operation | Passed |
| Employee POST operation | Passed |
| Read-after-write verification | Passed |
| Employee DELETE operation | Passed |
| Final database verification | Passed |

## 8. Key DevSecOps Learnings

Through this implementation, I learned:

1. Why running containers as root can introduce unnecessary security risks.
2. How to configure a read-only root filesystem.
3. Why applications may still need controlled writable temporary storage.
4. How `tmpfs` provides temporary storage inside a container.
5. How application filesystem restrictions can coexist with external database writes.
6. How to verify security configurations using Docker inspection commands.
7. Why application functionality must be tested after applying security controls.

## 9. Conclusion

The application container was successfully hardened using non-root execution, a read-only root filesystem, and dedicated temporary storage.

After implementing these controls, application health and employee database operations were tested successfully.

This exercise demonstrates practical container security hardening and the application of the principle of least privilege.

Note: These controls reduce certain container security risks but do not independently guarantee complete container security. Additional controls such as image scanning, secret management, Linux capability restrictions, network policies, and resource limits are also important.
