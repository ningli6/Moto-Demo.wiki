## Host

While you can setup the program in any server that runs Microsoft Windows Server, this guidance apples to AWS EC2 instance that runs Microsoft Windows Server 2012 R2 Base.

So if you decide not to set up your own server, you should create your AWS account, launch such an instance and log in to it.

Here is a bunch of things you need to do to configure or install before we can successfully deploy our code:

- [Download and install JDK for Windows x64.](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

- [Download and install an Eclipse IDE to compile our Java program.](https://eclipse.org/downloads/)

- For the server instance to accept incoming traffic, you need to configure security group associated with this instance from AWS console. You need to add HTTP protocol on port 80 and allow any source.

- Go to the Control Panel -> System and Security -> Windows Firewall, and turn of the Firewall on Guest and public networks. Otherwise its still going to block any incoming traffic.

- [Download and install Python 2](https://www.python.org/downloads/). Remember to add python to the environment variable for Windows. Go to Control Panel -> System and Security -> System -> Advanced system settings -> Environment Variables, append the path of your python installation for example C:\Python27 to the Path variable. Include the scripts folder as well. It will include some programs such as pip which is useful later. It should look something like:
`C:\ProgramData\Oracle\Java\javapath;%SystemRoot%\system32;%SystemRoot%;%SystemRoot%\System32\Wbem;%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\;C:\Program Files\Amazon\cfn-bootstrap\;C:\Python27\;C:\Python27\Scripts\`

- Install .NET Framework 3.5 features. Open Server Manager, add rules and features for this server. In Add Roles and Features Wizard navigate to Features section on the left panel and check .NET Framework 3.5(includes .NET 2.0 and 3.0). This is useful for later installations.

## Web Server Software

We use Apache HTTP Server to serve our website. Installing Apache HTTP Server can be a little bit complex. Following instructions provides a viable solution.

First checkout this page about [Using Apache HTTP Server on Microsoft Windows](https://httpd.apache.org/docs/2.2/platform/windows.html), which provides links of the binary package from numerous binary distributions. As the page indicates, the Apache HTTP Server Project itself does not provide binary releases of software, we will download a complied binary from [Apache Haus](http://www.apachehaus.com/cgi-bin/download.plx).

From the Apache Haus download page, we download Apache 2.4.18 x64. Unzip the downloaded folder, follow the instructions provided in the readme file. There is one caveat: be sure to install the required [Visual C++ 2012 x64 Redistributable Package](https://www.microsoft.com/en-us/download/details.aspx?id=30679). Otherwise the Apache Server cannot start. The instructions provided in the readme are quite straightforward, You should be able to get Apache running successfully.

At this time if you visit the public IP or public DNS of your instance, you should be able to see Apache Haus home page.

## Matplotlib
We use Matplotlib to plot some of the graphs. Matplotlib is a python 2D plotting library which produces publication quality figures in a variety of hardcopy formats and interactive environments across platforms. Installing it is a big deal for us but the process is also complicated for Windows platform. Here is a viable solution for our EC2 instance.

Before installation, you may want to checkout the [installing page](http://matplotlib.org/users/installing.html) first. As instructions indicates, a bunch of other software must be installed first.

##### Install Setuptools
Checkout the installation guide for [setuptools](https://pypi.python.org/pypi/setuptools/#windows-powershell-3-or-later). Download the [ez_setup.py](https://bootstrap.pypa.io/ez_setup.py) script and run it by python.
##### Install Numpy
First download [Microsoft Visual C++ Complier for Python 2.7](https://www.microsoft.com/en-us/download/confirmation.aspx?id=44266). Then issue the following command from prompt:
`pip install numpy`.
It should work out if you have configured environment correctly.
##### Install Python-dateutil
Visit the [installation page](https://pypi.python.org/pypi/python-dateutil/), download python wheel file. From the command prompt navigate to the folder containing that file, then type the following command:
`pip install python_dateutil-2.4.2-py2.py3-none-any.whl`
##### Install Pytz
Visit the [installation page](https://pypi.python.org/pypi/pytz), download python wheel pytz-2015.7-py2.py3-none-any.whl. From the command prompt type the following command:
`pip install pytz-2015.7-py2.py3-none-any.whl`
##### Install Pyparsing
Visit the [installation page](https://pypi.python.org/pypi/pyparsing/2.0.7) and download python wheel pyparsing-2.0.7-py2.py3-none-any.whl. From the command prompt issue the command:
`pip install pyparsing-2.0.7-py2.py3-none-any.whl`
##### Install Cycler
Visit the [installation page](https://pypi.python.org/pypi/Cycler) and download python wheel cycler-0.9.0-py2.py3-none-any.whl then issue the command from the prompt:
`pip install cycler-0.9.0-py2.py3-none-any.whl`
##### Install Matplotlib
Finally we can install matplotlib. Just issue the command from the prompt:`pip install matplotlib`.

## Matlib Runtime

The MATLAB Runtime is a standalone set of shared libraries that enables the execution of compiled MATLAB applications or components on computers that do not have MATLAB installed. Some of our plotting features use MATLAB code. However invoking MATLAB each time for plotting is way too expensive. So we export our MATLAB code as a Java package and integrate with our Java program. The package can be called from our Java code then and execute with MATLAB Runtime which is a lot faster than invoking a MATLAB program.

To install MATLAB Runtime, go to this [MATLAB Runtime download page](http://www.mathworks.com/products/compiler/mcr/index.html?s_tid=gn_loc_drop). Download R2014a (8.3) version for 64-bit Windows. Install it to the default location.

Now in terms of the actual Java package, although you can certainly export the MATLAB code from MATLAB complier following guidance from Mathworks, the integrating process can be tricky. Here we provide compiled binary for the entire package so you don't have to start from scratch. It works with R2014a (8.3) runtime. All you need to do is to download the file, unzip it and put it on your Desktop as well. Make sure the folder goes by the name **plotMap** because our program relays on these paths. [Click here to download](https://drive.google.com/file/d/0Bya2OexmfkkDWnM3UGFRUmdROEU/view?usp=sharing).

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

On your desktop, create folder **motoData**, which is used to save simulation data each time the program starts. Create folder **motoPlot**, which is used to save plots based on simulation data. Create folder **motoDemo**, copy the python folder from source code into this folder. This folder is used for a bunch of python scripts for plotting and sending email, as well as the jar file for the entire program. With the plotMap
folder, which is used to handle plots with MATLAB, by now you should have four folders on your Desktop.

Open Eclipse, start a new Java project, copy the **folder** boot, client, javaEmail, javaPlot, server, simulation, utility to the src folder of the newly created project. Refresh the project in Eclipse and it should be able to compile. Export the project as a JAR file, to `C:\Users\Administrator\Desktop\motoDemo\launch.jar`, and select Boot as the Main class.