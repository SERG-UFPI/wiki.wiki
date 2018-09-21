# Instructions

**Every Friday**, you should post a small report (2-3 lines) with the major achievements of the previous week. An achievement is something that will be clearly part of your final work, i.e. that will be part of your thesis (PhD students), dissertation (MSc students), or final report (IC students). Examples: 

* I implemented features xx, yy, zz of MyTool;
* I collected data xx, yy, and zz for MyExperiment; 
* I run analysis xx on the data of MyExperiment; 
* I wrote a 1-page summary of three articles: xxx, yyy, and zzz;
* I wrote (or revised) section xx of the paper we will submit to conference yy.
* I wrote xx pages of my paper, thesis, thesis proposal, dissertation etc.
* Activities like meetings, attending classes, attending our bi-weekly seminars or even thinking about a solution are clearly important, but are not achievements by themselves. The same applies to administrative or scientific work (e.g. wiki or other services administration, etc).
* PhD students must start to fill their weekly progress report after passing at least three tests of the first stage of the qualifying exam;  MSc students must start after finishing the courses; IC students should submit after one month of work.

* The reports are sent every Monday morning to everyone (including Marco Tulio) through aserg_ufmg@googlegroups.com

# Weekly Report Submission System

To submit the weekly reports, use this system:

http://icse.labsoft.dcc.ufmg.br/weeklyreports 


# Restarting the Service

- Login into `icse.labsoft.dcc.ufmg.br` with a account with `sudo` permission
- Check current status: `sudo service web2py-server status`
- Stop the current service: `sudo service web2py-server stop`
  - Get process id: `ps aux | grep web2py-server`
  - Alternatively, kill manually using `sudo kill -9 <process_id>`
- Start a new service: `sudo service web2py-server start`