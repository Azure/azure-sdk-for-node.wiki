## Get Nodejs Runtime, NPM, and Git. 
1. From WebPI at http://www.windowsazure.com/en-us/downloads/?sdk=node, which will install nodejs runtime 0.6.20 and azure powershell tool and IISNode. 
2. Or from nodejs.org at http://www.nodejs.org/download/ for latest nodejs runtime/NPM only.
3. Install Git for Windows from [here](https://help.github.com/articles/set-up-git#platform-windows). 

## Get Azure SDK for Node, 
1. Create test folder and Download Node SDK source code via Git.From Git Bash, type the following command at the test folder you just created. 
    ``` 
  git clone https://github.com/WindowsAzure/azure-sdk-for-node.git 
    ``` 
    then type command for the branch you like to run test (eg. dev branch here, if run on master branch, no need to run "git checkout dev" cmd below) 
    ``` 
    cd azure-sdk-for-node 
    git checkout dev 
    ```     
2. Run NPM package installation, At the same git bash console above, make sure all the npm packages installed success
    ``` 
    npm install 
     ``` 
## Azure Account Setup. 
1. Launch cmd console as admin at your test folder\azure-sdk-for-node, at the cmd console, run the following: 
 ``` 
set AZURE_APNS_CERTIFICATE_FILE=C:\test\cert2\yourpfxtfile.pfx 
set AZURE_APNS_CERTIFICATE_KEY=your certificate key
set AZURE_CERTIFICATE_FILE=C:\test\cert2\yourcertificatefile.cer 
set AZURE_CERTIFICATE_KEY_FILE=C:\test\cert2\yourcertificatefile.pfx 
set AZURE_SERVICEBUS_ACCESS_KEY=p5Td17PUrpwH4bWJOMT7... 
set AZURE_SERVICEBUS_ISSUER=owner 
set AZURE_SERVICEBUS_NAMESPACE=your servicebus namespace 
set AZURE_STORAGE_ACCESS_KEY=+qVg/q/K3DVUsdISEaelqwdbW+eJHdB6ZQt+v+qRqSR....
set AZURE_STORAGE_ACCOUNT=yourstorageaccountname
set AZURE_STORAGE_DNS_SUFFIX=core.windows.net 
set AZURE_SUBSCRIPTION_ID=6cf77b23-e09d-42...
set AZURE_MANAGEMENT_HOST=management.core.windows.net
set AZURE_SQL_TEST_LOCATION=US West 
set AZURE_SQL_DNS_SUFFIX=core.windows.net
set AZURE_WNS_PACKAGE_SID=yourWNSPackageSID
set AZURE_WNS_SECRET_KEY=yourWNSkey
set AZURE_GCM_KEY=yourGCMKey
set NOCK_OFF=true 
 ``` 
## Run Test
1. Run all unit test. Run the following cmd at cmd console of test folder\azure-sdk-for-node 
 ``` 
npm test  
 ``` 
2.Run test one by one. 
Go to yourtestfolder\azure-sdk-for-node\test\, edit the testlist.txt, put "# " at the beginning the line for the Unittest that not need to run, save testlist.txt file, run cmd
 ``` 
npm test  
 ``` 



