# Container Setup
```
docker build -t namegameimage .
docker run --name namegame -d -it -p 3000:3000 -p 35729:35729 -p 9005:9005 -v $(pwd):/app namegameimage
```

# Creating a Production Build
```
docker exec -it namegame bash
./run.sh build
firebase login
firebase deploy
```
