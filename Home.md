Welcome to the VIR1-CORE wiki!

# Why we created this repo
In the VIR1 course, we all create independent modules that will be mixed together to create an automation script. Since we are all connecting to AWS (using the official SDK) and logging all actions, all of the common code needs to be bundled into a 'core' repository/package.

# How this repo will be used
The diagram below describes the two solutions discussed to share code between all members of VIR1. As you can see, there are two approaches: [npm packages](https://docs.npmjs.com/creating-node-js-modules) and [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).

We opted for the npm package approach because the submodule one would require developers to manually manage which upstream version to use. Also, git submodules can be a bit difficult to learn about at first if you are not an advanced git user.

The npm package allows the developer team to easily fetch bug fixes and new features from the upstream by only typing `npm update`.

The **core** repo provides classes to connect to AWS servers, to log all interactions between the client and remote servers and a json helper that will parse a configuration file.

![Workflow diagram](https://github.com/Thynkon/VIR1-CORE/blob/master/doc/work_flow.svg)

# Technologies
## [Log4js](https://log4js-node.github.io/log4js-node)
Since we need to log all actions, we have to create log files. Thanksfully, there already is a library created by the community called **logs4js** which was inspired by [log4j](https://logging.apache.org/log4j).

The **FileLogger** class provided by this project was created by [Yannick Baudraz](https://github.com/yannickcpnv). **log4js** was chosen as the log library because it is one of the most popular nodejs log packages and it is under active development. Also, if we decide to store logs in a remote server, the migration process can be easily done as we can see [here](https://www.pnk.sh/courses/log4js-with-nodejs).

# Action plan