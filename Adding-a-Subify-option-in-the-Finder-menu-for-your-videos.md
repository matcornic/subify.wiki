* Open Automator
* Create a Service
* On top :
  * Service receives select => *Movie files*
  * In => *Any application*
* Drag & drop a *Run shell script* action
  * Shell => `bin/bash`
  * Pass input => *as argument*
  * Copy the following code in the input :

```shell
# Change "/projects/go/bin/subify" by the path of your downloaded binary
/projects/go/bin/subify dl "$1" -o
```

* Save to "Subify"
* Enjoy your video with subtitles in one click



 