The following instructions outline how to set up your Hadoop development environment. The instructions are aimed to be agnostic of the platform the stack is installed on, so a working knowledge of the specifics of your GNU/Linux distribution or other such Unix based operating system is assumed.

# Prerequisites
Before beginning, please ensure that you have the following tools installed, using your favorite package manager to install them where applicable.

## Hardware
- At least 4 GB of RAM
- At least 20 GB of free storage space
- A CPU with 64-bit architecture

## Tools and dependency managers
- `java` (JDK >= 8)
- `hadoop` (Hadoop version >= 2.7.1)
- `ssh` (openssh-server)

## Setup
<ol>
<li> Java setup: <ul>
  <li> Type `java -version` command in Terminal. If your Java Installation is successful, you will see the corresponding version. For example, 

  ```
  $ java -version
  openjdk version "16.0.1" 2021-04-20
  OpenJDK Runtime Environment (build 16.0.1+9-24)
  OpenJDK 64-Bit Server VM (build 16.0.1+9-24, mixed mode, sharing)
  ```
  indicates that OpenJDK 16.0.1 was installed successfully into the user's computer.
  </li></ul>
</li>
<li> ssh setup <ul>
  <li> Check your ssh version in your terminal. If you get an output, for example, 

  ```
  1:8.2p1-4
  ```
  then ssh was successfully installed. </li>
  <li> Verify that ssh is working, using:

  ```
  sudo service ssh status
  ```
  The active parameter should be active and running. </li>
  <li> Hadoop requires ssh access to manage its nodes. To generate a passwordless RSA key pair, use:

  ```
  ssh-keygen -t rsa -P ""
  ```
  When prompted to enter the file in which to save the key, just hit Enter without typing anything.
  Wait until you get the key's randomart image. </li>
  <li> Save the public key into authorized keys using:

  ```
  cat /home/<username>/.ssh/id_rsa.pub >> /home/<username>/.ssh/authorized_keys
  ```
  Replace &lt;username&gt; with your username (Click on files and go to home directory to see your username). </li>
  <li> Change the permissions of ssh and authorized_keys using

  ```
  sudo chmod 700 ~/.ssh
  sudo chmod 600 ~/.ssh/authorized_keys
  ```
  Now your ssh configuration is ready. </li>
</li>
<li> Hadoop Setup </li>
