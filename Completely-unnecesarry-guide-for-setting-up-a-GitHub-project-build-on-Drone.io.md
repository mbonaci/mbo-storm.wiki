That's how easy it is (even easier than `Travis-CI`):
* go to [http://drone.io](http://drone.io) and open a new account (if you already don't have one)  
Drone.io's beautiful home page:
![Drone.io home page](http://i1329.photobucket.com/albums/w548/mbonaci/github%20drone%20io%20post/droneio-home-page_zps8ca03a00.jpg)
* click on `New Project` and select the repository that hosts your project (besides GitHub, you can pull your project from `BitBucket` and `Google Code`)
* choose your project by clicking `Select` button
* select the build system for your project:
![Drone.io build systems](http://i1329.photobucket.com/albums/w548/mbonaci/github%20drone%20io%20post/droneio-buid-systems_zps1012f16a.jpg)

* that pulls up the default script for the build system of your choice
* for standard maven project add these two lines:

```
mvn clean install -DskipTests=true
mvn test
```

* click `Save` and on the next screen, click `Build now` and watch the magic happen
* that's it, the only thing I'm missing is to be able to auto-scroll the console output

## _**Storm WordCount topology build**_
Here's how it looks:
![Storm build](http://i1329.photobucket.com/albums/w548/mbonaci/github%20drone%20io%20post/drone-io-successful-storm-build_zpsc2d4485b.jpg)

## _**Scala specific note:**_  
If you project uses Scala version above 2.10. be prepared for failed build, since the current Scala version of Drone.io is 2.9.2.
![Failed Scala build](http://i1329.photobucket.com/albums/w548/mbonaci/github%20drone%20io%20post/scalautiltry-build-log_zps5da20985.jpg)
So, if you're using new features, like `scala.util.Try` you'll have to wait a bit for Drone.io to update the Scala version:
![scala.util.Try](http://i1329.photobucket.com/albums/w548/mbonaci/github%20drone%20io%20post/scala-util-try_zps2570c0e4.jpg)