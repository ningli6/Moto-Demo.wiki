## Host

While you can setup the program in any server that runs Microsoft Windows Server, this guidance apples to AWS EC2 instance that runs Microsoft Windows Server 2012 R2 Base.

So if you decide not to set up your own server, you should create your AWS account, launch such an instance and log in to it.

Here is a bunch of things you need to do to configure or install before we can successfully deploy our code:

- [Download and install JDK for Windows x64.](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

- [Download and install an Eclipse IDE to compile our Java program.](https://eclipse.org/downloads/)

- For the server instance to accept incoming traffic, you need to configure security group associated with this instance from AWS console. You need to add HTTP protocol on port 80 and allow any source.

- Go to the Control Panel -> System and Security -> Windows Firewall, and turn of the Firewall on Guest and public networks. Otherwise its still going to block any incoming traffic.

- [Download and install Python 2](https://www.python.org/downloads/). Remember to add python to the environment variable for Windows. Go to Control Panel -> System and Security -> System -> Advanced system settings -> Environment Variables, append the path of your python installation for example C:\Python27 to the Path variable. It should look something like:
`C:\ProgramData\Oracle\Java\javapath;%SystemRoot%\system32;%SystemRoot%;%SystemRoot%\System32\Wbem;%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\;C:\Program Files\Amazon\cfn-bootstrap\;C:\Python27\`

## Web Server Software

We use Apache HTTP Server to serve our website. Installing Apache HTTP Server can be a little bit complex. Following instructions provides a viable solution.

First checkout this page about [Using Apache HTTP Server on Microsoft Windows](https://httpd.apache.org/docs/2.2/platform/windows.html), which provides links of the binary package from numerous binary distributions. As the page indicates, the Apache HTTP Server Project itself does not provide binary releases of software, we will download a complied binary from [Apache Haus](http://www.apachehaus.com/cgi-bin/download.plx).

From the Apache Haus download page, we download Apache 2.4.18 x64. Unzip the downloaded folder, follow the instructions provided in the readme file. There is one caveat: be sure to install the required [Visual C++ 2012 x64 Redistributable Package](https://www.microsoft.com/en-us/download/details.aspx?id=30679). Otherwise the Apache Server cannot start. The instructions provided in the readme are quite straightforward, You should be able to get Apache running successfully.

At this time if you visit the public IP or public DNS of your instance, you should be able to see Apache Haus home page.

## Matplotlib
We use Matplotlib to plot some of the graphs. Matplotlib is a python 2D plotting library which produces publication quality figures in a variety of hardcopy formats and interactive environments across platforms. Installing it is a big deal for us but the process is also complicated for Windows platform. Here is a viable solution for our EC2 instance.

Before installation, you may want to checkout the [installing page](http://matplotlib.org/users/installing.html).

## Compile and Deploy
Get the source code from this Github repo. Generally you can download through https link from the repo. The files contained in the source code folder are:

| Files        | Purpose           |
| ------------- |:-------------:|
| Readme.md     | Introduction |
| .gitignore    | Git ignore file |
| boot | Entry of the program |
| client | Class |
| javaEmail | Code for Sending email |
| javaPlot | Code for plotting |
| matlab | Script for plotting |
| python | Script for plotting and sending emails|
| server | Class |
| simulation | Class |
| test | Unit test |
| utility | Basic utility class |
| web | Website |

Copy the **content** of web folder to Apache htdocs folder.

On your desktop, create folder motoData, which is used to save simulation data each time the program starts. Create folder motoPlot, which is used to save plots based on simulation data.

Open eclipse, start a new Java project, copy the **folder** boot, client, javaEmail, javaPlot, server, simulation, utility to the src folder of the newly created project. Refresh the project in Eclipse and it should be able to compile.