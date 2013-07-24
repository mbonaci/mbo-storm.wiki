Relatively fast, definitely opinionated tutorial.  

As you may have already heard, in "Travis CI", **CI** stands for **Continuous Integration**.  
And Travis stands for Travis (!).  

**Continuous Integration** is the umbrella for various techniques and practices that every self-respecting software project should employ.  
The main goal is to eliminate the long and tedious integration process, the work that you normaly have to do between version's final development stage and its deployment in production.
So you routinely perform (or rather, CI performs for you) the same sequence of steps, thus making the whole process polished and reliable. 

In a few lines, CI is:
* Build automation - every commit/push to an scm repo automatically triggers a new build
* Test automation - tests are evaluated as integral part of the build process (that's old news, right?)
* SCM integration - primarily to facilitate build automation, but also to be able to report on issues, versions, milestones, ...
* Project management integration - Basecamp, Campfire, Acunote and other PM tools (people, tasks, schedules, ...)
* Project Dashboard - everything is out in the open (generaly without any read access restrictions, making it available to all interested parties)

### A little angry note about CI adoption
From my standpoint, CI's most important feature is reporting. The fact that you can see whether builds are passing, test are failing, who did what, when and how (web-based scm) are invaluable tools in every project's toolchain.  
Although CIs are often (rightfully) attributed to open source projects, there's no reason why you shouldn't be able to use it with equal success in a closed, corporate environment.  
Besides all the political bullshit, that is.  
The one thing I learned in my early days is that, in traditional corporate environments, you can find software project managers that earned their position with years of manipulation, usurpation and other admirable practices. So, understandably, introduction of a CI is not in their best interest. They don't want transparency. Their whole job sometimes boiles down to owning all the information and then strategically feeding specific (slightly adjusted) parts to different channels.  
The whole *chicken and egg* problem is that they are the ones that decide on whether to use CI or not. So, if you ever hear stuff like "That would only slow us down", "This project is too small", "We are doing just fine without it" or "We don't have necessary experience", remember this and just smile (if you're coolheaded enough. I'm unfortunatelly not :)  

## Integrate your GitHub project with Travis-ci
OK, now that all the frustration is out, let's do some actual CI-SCM integration.
* First go to https://travis-ci.org/ and sign in with your GitHub account.
* In the upper right corner click on your name (or choose `Accounts`) to open your Travis-ci profile.  
You'll be presented with list of your GitHub projects (only the ones where you have administrative authority)  
* Toggle the switch on one of your projects and then click on <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAMAAAAoLQ9TAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyJpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuMC1jMDYwIDYxLjEzNDc3NywgMjAxMC8wMi8xMi0xNzozMjowMCAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENTNSBNYWNpbnRvc2giIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6Q0U1QTlDRERGREQzMTFFMUFDNEREQzAwMkZFNkVGNjQiIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6Q0U1QTlDREVGREQzMTFFMUFDNEREQzAwMkZFNkVGNjQiPiA8eG1wTU06RGVyaXZlZEZyb20gc3RSZWY6aW5zdGFuY2VJRD0ieG1wLmlpZDpDRTVBOUNEQkZERDMxMUUxQUM0RERDMDAyRkU2RUY2NCIgc3RSZWY6ZG9jdW1lbnRJRD0ieG1wLmRpZDpDRTVBOUNEQ0ZERDMxMUUxQUM0RERDMDAyRkU2RUY2NCIvPiA8L3JkZjpEZXNjcmlwdGlvbj4gPC9yZGY6UkRGPiA8L3g6eG1wbWV0YT4gPD94cGFja2V0IGVuZD0iciI/PugPDoAAAAAwUExURaampre3t7S0tLm5udra2tLS0tzc3ODg4MfHx7+/v+bm5urq6s7Ozv///6ioqNbW1njQEeIAAAAOdFJOU/////////////////8ARcDcyAAAAF1JREFUeNp8j0sSgCAMQ0M/FkH0/rcVXBTqjHaX109StFfhBwhbAAKNEwm1NVsAIRelCRSjNgdDJxa/sXd9uO3F1LV5DhnLp81gpCUjLUl7rwbweEgAxtv3t7cAAwC4EAqg5decxgAAAABJRU5ErkJggg==> icon to open selected project's `Service Hooks` page on GitHub .

To get to the same place from your GitHub project, go to `Settings` > `Service Hooks`.  
* On the `Service Hooks` page scroll down to Travis and you'll notice that the hook is already activated. Click on "Travis".
* Click on `Test Hook`.  
You'll soon (depending on the availability of a Travis worker and the size of your project) get an e-mail telling you that `your project build has failed` (unless you're on Ruby and you're lucky as hell). I don't know what kind of projects you run there, but this is not OK, my friend.  
* Now, completely ignoring my previous comment, open the root of your GitHub project and create a new file named `.travis.yml`.  
That's the file that will contain your Travis configuration for the repo. YML extension stands for [YAML](http://en.wikipedia.org/wiki/YAML) (YAML Ain't Markup Language), which is basically a specification for data exchange format, similar to JSON.  
* According to the programming language of your project, fill in the Travis settings in your newly created `.travis.yml` file. Use [Travis getting started documentation](http://about.travis-ci.org/docs/user/getting-started/) to find default settings for your language.


