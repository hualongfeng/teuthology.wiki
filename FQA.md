# FQA

## How can I view the output log of teuthology in real time?

1.Log in the teuthology machine provided in email from [hualong.feng@intel.com](mailto:hualong.feng@intel.com)

2.After running the teuthology command, you will see a web link in the last line of the output log

![1590489077949](FQA.assets/1590489077949.png)

3.View the website

![1590489084345](FQA.assets/1590489084345.png)

4.Click the log link to view the log URL

![1590489114232](FQA.assets/1590489114232.png)

5. Replace http://10.239.40.205 with /home/teuthworker to get log dir, run `tail -f {log dir}`

![1590489122226](FQA.assets/1590489122226.png)

## How to locate the place where the error occurred  

On the log log page, you can search for the `run_tasks` keyword to know that an error occurred in that task, and then during the next test, you can wait to run the task and log in to the machine to check the specific reason.

![1590507285428](FQA.assets/1590507285428.png)

## Proxy configuration when running qemu task.
```yaml
#cloud-config-archive

- type: text/cloud-config
  content: |
    output:
      all: '| tee -a /var/log/cloud-init-output.log'

# allow passwordless access for debugging
- |
  #!/usr/bin/env bash
  exec passwd -d ubuntu

- |
  #!/usr/bin/env bash
  dhclient
  echo "Acquire::http::proxy \"http://child-prc.intel.com:913\";">>/etc/apt/apt.conf.d/proxy.conf
  echo "Acquire::https::proxy \"http://child-prc.intel.com:913\";">>/etc/apt/apt.conf.d/proxy.conf
  echo "nameserver 10.248.2.1" >> /etc/resolv.conf
  apt-get update
  export http_proxy=child-prc.intel.com:913
  export HTTP_PROXY=child-prc.intel.com:913
  export https_proxy=child-prc.intel.com:913
  export HTTPS_PROXY=child-prc.intel.com:913

  # mount a NFS share for storing logs
  apt-get update
  apt-get -y install nfs-common
  mkdir /mnt/log
  # 10.0.2.2 is the host
  mount -v -t nfs -o proto=tcp 10.0.2.2:{mnt_dir} /mnt/log

  # mount the iso image that has the test script
  mkdir /mnt/cdrom
  mount -t auto /dev/cdrom /mnt/cdrom
```

## How to generate ssh public key

This example is regenerated based on the existing ssh public key. The red highlighted part is what you need to provide

![1590507464668](FQA.assets/1590507464668.png)

