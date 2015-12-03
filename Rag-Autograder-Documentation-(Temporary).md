#Autograder Operation: 

* Currently autograder is deployed to Amazon EC2 on the saasbook account 
* The instance is Aaron edXMOOCGrader Summer 15 Dev. Queue = cs169-rev-development, which uses the ssh key RAG-Summer-15.pem. Armando Fox, Chick Markley, Sam Joseph, Aaron Zhang have this key. aaron.zhang@berkeley.edu
* There are two instances of the autograder that serve two edX XQueues each running in a detached tmux window. 
  * The first one is in the tmux session autograder which serves the queue cs169-rev-development and is meant for development
  * The second one is the tmux session rag-production-console which serves the queue cs169-rev-production and is meant for production grading. 
* The main point of entry to rag is the run_autograder.rb file, which requires necessary files and starts an autograder according to the config file. 
* The autograder meant to be crash resilient but some badly formatted submissions will cause it to crash. * Therefore, we run it in a bash loop so that it will restart on failure. Each time a crash happens logs are flushed to disk in logs/ for debugging. 
* Command to run autograder: ```while true; do bundle exec ruby run_autograder.rb /home/ubuntu/rag_production/config/config.yml;```

##Set up EC2 Instance:

* To set up EC2 instance, boot an Ubuntu AMI. We use ubuntu/images/ebs/ubuntu-trusty-14.04-amd64-server-20140416.1 - ami-018c9568
* Copy this script https://github.com/saasbook/rag/blob/master/ubuntu-install.sh to ~/, and then run it to set up dependencies
* For solutions in private repos you will need an ssh key so the autograder can pull them. This can be placed in ~/.ssh/id_rsa. 

##Start/Restart the Autograder: 

* If you need to restart the autograder for whatever reason, go into to the tmux session, kill the current process, and start it again. You can then detach it again to allow it to run in the background :

```
ubuntu@ip-10-81-170-195:~$ tmux list-sessions
3: 1 windows (created Fri Oct  2 17:57:10 2015) [178x43]
4: 1 windows (created Fri Oct  2 18:00:50 2015) [178x43]
autograder: 1 windows (created Tue Sep 22 02:55:24 2015) [178x43]
rag-production-console: 1 windows (created Fri Oct  2 17:54:59 2015) [143x39]
$ tmux attach -t rag-production-console 
$ ^C # kill current autograder, if running
$ while true; do bundle exec ruby run_autograder.rb /home/ubuntu/rag_production/config/config.yml; done # run the autograder in a bash loop 
```
Autograder Queue Configuration: 
Autograder Troubleshooting:
HW4:


