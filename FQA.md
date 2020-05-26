# FQA

## How can I view the output log of teuthology in real time?

1.Log in the teuthology machine provided in email from [hualong.feng@intel](mailto:hualong.feng@intel)

2.After running the teuthology command, you will see a web link in the last line of the output log

![1590489077949](FQA.assets/1590489077949.png)

3.View the website

![1590489084345](FQA.assets/1590489084345.png)

4.Click the log link to view the log URL

![1590489114232](FQA.assets/1590489114232.png)

5. Replace http://10.239.41.107 with /home/teuthworker to get log dir, run `tail -f {log dir}`

![1590489122226](FQA.assets/1590489122226.png)