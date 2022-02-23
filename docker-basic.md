Build

```
docker build --tag tagname "/path" -f "Dockerfile"
```

Run

```
docker run -it --rm  -v "/path-to-mount":/app --name container-instance-name --user dgx80:dgx80 image-name
```

Commit

```
docker commit container-instance-name repository:tag

```

Push

```
docker push repository:tag
```