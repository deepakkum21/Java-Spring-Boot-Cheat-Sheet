# Why Deleting a Docker Container (`docker rm`) Does Not Free All Disk Space — Interview Study Guide

**Source:** _Database Sharding Explained for Beginners (with Hands-On Labs)_ (`https://youtube.com/shorts/6dzjd6wk1EE?si=OJNNHr2XZf2rHS54`)

## 1. The Scenario & Symptom

- **Setup:** A CI/CD pipeline runs integration tests on every code change by spinning up fresh Postgres and app containers, inserting ~500 MB of test data, and then stopping and removing the containers with `docker rm`.
- **Symptom:** After ~200 runs over two weeks, `docker ps -a` shows zero containers, yet **100 GB** of disk space is consumed—and `docker system prune` does not reclaim it.

---

## 2. Root Cause: Anonymous Volumes

- **Container Writable Layer vs. Volumes:**
  - Normal temporary files written inside a container go into its thin **writable layer**, which is deleted when `docker rm` runs.
  - Official database images (like Postgres) define a `VOLUME` instruction in their `Dockerfile` pointing to the database data directory.
- **What Happens Automatically:**
  - Because no named volume was explicitly mounted, Docker automatically creates an **anonymous volume** (with a random hash ID) on the host disk for every container run.
  - All ~500 MB of Postgres test rows are written to this anonymous volume rather than the container's writable layer.
- **Why `docker rm` Leaves It Behind:**
  - By design, volumes persist beyond a container's lifecycle to protect stateful data from accidental container deletion (`docker rm` removes only the container and its writable layer).
  - 200 CI runs $\times$ 500 MB = **200 orphaned anonymous volumes** (~100 GB).

---

## 3. Diagnosis, Cleanup & Prevention

| Goal                          | Command                         | Behavior / Notes                                                                                                   |
| :---------------------------- | :------------------------------ | :----------------------------------------------------------------------------------------------------------------- |
| **Diagnose disk usage**       | `docker system df`              | Breaks down space used by images, containers, build cache, and **volumes**.                                        |
| **Reclaim existing space**    | `docker volume prune`           | Removes unused **anonymous volumes** by default (preserves named volumes unless `-a` / `--all` is passed).         |
| **Reclaim via system prune**  | `docker system prune --volumes` | Standard `docker system prune` skips volumes by default; `--volumes` explicitly includes unused anonymous volumes. |
| **Prevent on manual removal** | `docker rm -v <container>`      | Removes the container **and** its associated anonymous volumes.                                                    |
| **Prevent automatically**     | `docker run --rm ...`           | Automatically deletes both the container and its anonymous volumes upon exit.                                      |

---

## 4. Interview Quick Takeaways

- **Core Answer:** `docker rm` deletes a container's writable layer, not its volumes. Images with a `VOLUME` instruction (such as Postgres) automatically generate **anonymous volumes** that persist on disk unless explicitly removed.
- **Best Practice for Ephemeral CI Containers:** Always launch test containers with `docker run --rm` (or clean up with `docker rm -v` / `docker-compose down -v`) so anonymous volumes do not leak disk space over time.
