# Lab 9: Docker Volumes and Data Persistence

## Objective
By the end of this lab, you will be able to:
- Declare a volume in a Dockerfile using `VOLUME`.
- Inspect a container's mounts with `docker inspect`.
- Reuse a volume from a stopped container and verify that its data is still available.
- Create an anonymous volume at runtime with `-v /data` and share it with another container.
- Use a bind mount to write a file from a container and read it on the Ubuntu host.
- Create a named volume and reuse its data after the first container is removed.
- Verify that a MongoDB document persists after replacing the database container.
- Locate volume data, identify dependent containers, and clean up unused volumes.

## Lab Structure
- `task1/Dockerfile`: The Dockerfile used to build the `volume-demo` image.
- `Lab9_Solution.pdf`: The final solution document containing all required screenshots and captions.
- `screenshots/`: Directory containing the 13 required evidence screenshots for the lab tasks.

## Summary of Tasks Completed
1. **Task 1**: Shared a Docker volume (`/myvolume1`) between `container1` and `container2`.
2. **Task 2**: Created an anonymous volume at `/data` and reused it with `container3`.
3. **Task 3**: Shared host files with a container using a bind mount (`~/host:/data`).
4. **Task 4**: Created and reused a named volume (`shared-data`).
5. **Task 5**: Persisted MongoDB data across containers using the `mongo-data` named volume.
6. **Task 6**: Inspected and cleaned up Docker volumes using `volume rm` and `volume prune`.

## Note
The screenshots for this lab are available in the `screenshots/` directory.
