#### How to install dsapp
Steps to install or update dsapp on a SLES server<br />
Type "dsapp" without quotes to run dsapp

***Download dsapp***<br />
Copy and paste into a SLES terminal<br />
<sub>`wget -O dsapp.zip https://github.com/snielson/dsapp_python/releases/download/latest/dsapp.zip`</sub>

**New Install**<br />
1. Unzip the dsapp.zip<br />
`unzip dsapp.zip`<br />
2. Install dsapp rpm<br />
`rpm -ivh dsapp-<version>.noarch.rpm`

**Update**<br />
1. Unzip the dsapp.zip<br />
`unzip dsapp.zip`<br />
2. Update dsapp<br />
`rpm -Uvh dsapp-<version>.noarch.rpm`

**Testing pre-builds**<br />
1. Remove any old build of dsapp<br />
`rpm -e dsapp`<br />
2. Unzip the dsapp.zip<br />
`unzip dsapp.zip`<br />
3. Install dsapp rpm<br />
`rpm -ivh dsapp-<version>.noarch.rpm`