# How to use teuthology

## Reproduct the community issues

Use [PR34109](https://github.com/ceph/ceph/pull/34109) as an example:

1. The community provides [an error test result](http://pulpito.ceph.com/kchai-2020-03-24_03:31:20-rados-wip-kefu-testing-2020-03-23-2313-distro-basic-smithi/4885809/), check [the log](http://qa-proxy.ceph.com/teuthology/kchai-2020-03-24_03:31:20-rados-wip-kefu-testing-2020-03-23-2313-distro-basic-smithi/4885809/teuthology.log)

![1590486392025](uploads/1dae5beac7ce749871e90524972a3105/1590486392025.png)

2. Check the description raw in the config configuration in the log

![1590486425971](uploads/c211d775cf509cd393834b34e3261e69/1590486425971.png)

From the above, we can see that the suite is located in the `rados/standalone` directory, and the workload is the `osd.yaml` file. 

3. Get the commit id of the PR. The commit id here is `e80d3f7a891af99ba0d4cfe99e5530016ca867ac`

![1590486484582](uploads/6f96b20fc70f1bbf134e344b77b446fe/1590486484582.png)

4. Obtain the ssh public key on the development machine. Using the `ssh-keygen` command, the ssh public key is located in the `~/.ssh/` directory and ends with `.pub`. Get the content of the file.

5. Email to send ssh public key to hualong.feng@intel.com. 

6. Create a new branch of the current PR. If you want to use the branch binary package, the branch name must start with the keyword `intel`) (for example: the branch name is `intel-optimizing-bluestore-lock`). Or not, you can use your github repository, just change the parameter "--ceph-repo" point to your github repository. Push the branch to `git@10.239.241.148:ceph/ceph.git`(not available now) or `http://10.239.241.148/ceph/ceph.git` (premise, there is a response in step 5;

![1590486547298](uploads/5c1ebec41938519e79ad06bf9624f1a5/1590486547298.png)

7. Wait for the branch in step 6 to be built into the binary package. (If there is no ceph package currently built, then the binary package can be compiled in 1 hours. After completion, there will be an email notification. You can also log in to [the website](http://10.239.41.107/gitbuilder/) to check, or log in [the log website ](http://10.239.41.107/gitbuilder_log/fail/)to check whether the compilation failed and the reason for the failure)

![1590486580291](uploads/7442d6fb5c098788172049fef0eaa112/1590486580291.png)

![1590486586342](uploads/911be213d8527a35bb4640a9976ba91a/1590486586342.png)

8. Get a teuthology user from response email and log in to the machine to change the password.
9. Log into the teuthology machine. (eg: `ssh worker1@10.239.241.185 –p 22`)
10. Copy ~ / expamle.sh into a script file of your own. example: `cp ~/example.sh ~/test.sh`
11. Modify the script file copied in step 10. example:

```bash
#!/bin/bash

teuthology-suite -vv  \
                 --machine-type plana \
                 --teuthology-branch fenghualong \
                 --email hualong.feng@intel.com \
                 \
                 --suite-rep https://github.com/ceph/ceph.git \
                 --suite-branch master
                 --suite-relpath qa \
                 --suite rados/standalone \
                \
                 --ceph-repo https://github.com/ceph/ceph.git \
                 --ceph intel-optimizing-bluestore-lock \
                 --sha1 fc8a6a296ec10e052d4798fd52e107b7a9c9db90 \
                \
                 --kernel distro \
                 --flavor basic \
                \
                 --distro ubuntu \
                 --distro-version 20.04 \
                \
                --owner fenghl \
                --timeout 3600 \
                \
                --filter osd
```



12. Execute the script. After the execution, you can see the log webpage connection of the job at the end of the output log. Here, you can refresh the webpage to achieve the real-time log refresh effect, so as to judge the current status. The Pulpito website is `http://10.239.40.205:8081`

![1590486686689](uploads/ce930b209fbfa3c4150168f8c6a7c864/1590486686689.png)

![1590486703205](uploads/1a55790c0075cb3851da3d8e73744f70/1590486703205.png)

![1590486708471](uploads/391ff65e8d4f0f4af42de6d1449870d9/1590486708471.png)

13. You can check whether the current job is expected to run through the log description. You can also view the remaining information. Or log in to the corresponding slave node and check the status.

14. Know which slave node the current job is running on. As can be seen from the figure below, the current job is running on the plana305 machine.

![1590486745027](uploads/c41777dfe228fe9d5dca19cdb8adcc87/1590486745027.png)

15.Log in to the slave node and view the information. The login command is `ssh ubuntu@plana305`.

16. At the end of the test, email [hualong.feng@intel.com](mailto:hualong.feng@intel.com) to notify finish testing

## Verify the function to add a new suite/tasks

Suppose your feature has been merged into the ceph master branch

17. Finish your suite/tasks.(For example: the directory structure of the suite is as follows)

  ![1590486861909](uploads/d10bd07c7819e8c68efd388aca6fcbc1/1590486861909.png)

18. From step 4 to step 6, step 8 to step 11. Because the binary package of the master branch is used here, skip the seventh step directly, and the branch branch name does not contain the intel keyword. Modify the copied script file.

    ```bash
    #!/bin/bash
    
    teuthology-suite -vv  \
                     --machine-type plana \
                     --teuthology-branch master \
                     --email hualong.feng@intel.com \
                     \
                     --suite-rep http://10.239.241.166/ceph/ceph.git \
                     --suite-branch qa-test-for-immutale-object-cache \
                     --suite-relpath qa \
                     --suite rbd/ro \
                    \
                     --ceph-repo http://10.239.241.166/ceph/ceph.git \
                     --ceph master \
                     --sha1 ba805463ec24e1cab34f27f70162ebbddf5d68c7 \
                    \
                     --kernel distro \
                     --flavor basic \
                    \
                     --distro ubuntu \
                     --distro-version 20.04 \
                     --timeout 3600 \
                    \
                     --owner fenghl  \
                    \
                    --filter qemu
    ```

    

19. For the remaining steps, refer to steps 12-16. 