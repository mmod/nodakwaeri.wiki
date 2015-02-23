## Pre-Installation Notes

This documentation is based on Debian Wheezy x86_64. 

Installation on Linux is rather straight-forward. Currently, I am no longer providing pre-compiled binaries for Linux since build tools are so freely accessible, and because Node-js host providers should have any tools needed for building available to their consumers.

* If you'd like to help support other systems please submit a pull request.  I do not own a Mac (not unfortunately :P), do not run SunOS, and will not run x86 32-bit (typically).

<b>Just a note:</b> Building is not difficult what-so-ever.  Yes there may be some pre-requisites but it's really not that bad.


## Prerequisites

1. Git (Latest, required by Node-js)
1. Node-js (x86 or x64, the architecture should match your MySQL Community Server Installation)
2. Python (`2.7.x` x86 or x64, required by node-gyp)
3. node-gyp (Install via Node: `npm install node-gyp -g`)
4. MYSQL Community Server `5.5`+ (if node.js is 64-bit, so should be your mysql server). At this time `5.6.x` is recommended, build did not complete properly using `5.7.4-m14` dev release.
5. Boost headers. You are not required to build any boost libraries. You could install boost via `apt-get`.

<b>Note regarding MySQL Server</b>

* On Linux, there is no `MYSQL_DIR` system variable. Instead, we use <i>mysql_config</i> to properly set compile and runtime settings for the Node binary.  Please ensure <i>mysql_config</i> is available on your system by running `/> mysql_config` directly in your terminal.  If it is not found, please run `/>apt-get install libmysql-dev`.

* If you are using custom library locations or repositories (such as MySQL's APT Repository), you are probably missing a link to `libmysqlclient_r.so`.  To fix this, create a symlink (where `libmysqlclient.so` is located - someplace known by your OS) named `libmysqlclient_r.so` which targets `libmysqlclient.so`.  Do not forget to `/>sudo ldconfig` afterwards.

<b>Note regarding Boost</b>

* Since you are not required to build any boost libraries for MySQL Connector C++ or nodamysql, if you choose to use a custom or manually managed boost installation instead of using Debian's currently packaged version; Be sure to get a copy of [Boost 1.55.0+](http://boost.org), extract it, and copy the '<b>boost</b>' folder to your <i>/usr/include</i> or <i>/usr/local/include</i> directories (Of course, you may have to refer to your favorite flav's documentation).  Make sure its <i>the</i> boost directory you are copying, the one which contains all the header files (it typically resides 1-2 levels down from the resulting extracted directory)

#### Prerequisite Recap & Additional Information
  * On Debian/Linux or Mac, just ensure that mysql_config is present on your system (try `mysql_config` right in terminal)
  * If it wasn't already apparent, you need the build tools.  There are so many guides out there for how to install the build bundles I won't get into it. Start by searching how to install `g++` or `build-dep` on Linux. 

If you meet the above requirements, you're ready to build. That wasn't bad at all huh?


## The actual install

To install (installing is how we build too!); open a terminal and `cd` to the root of your application. Run the following command:

```
path_to_application/> npm install nk-mysql
```


## Test your install

Browse to the root of your nodamysql module/addon:

```
path_to_nk-mysql/>  npm test
```

And watch ~45 various queries of various types execute successfully.