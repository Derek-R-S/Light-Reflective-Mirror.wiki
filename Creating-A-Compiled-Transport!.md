# Welcome to the Light-Reflective-Mirror wiki!

This will explain the step by step process on compiling a transport for use with the relay server!


## 1
Download the source code of the transport you would like to compile.

<img src="https://i.gyazo.com/dfde2b8cdfae0b6b10ecfb255e89e0d2.png" width=600>

## 2
Open up visual studio and create a new project. For the target framework, make it a Class Library (.NET Framework)

<img src="https://i.gyazo.com/c62d18892421e38f22708320cb83350f.png" width=600>

## 3
Name the project whatever you would like to name it, for this example I'm compiling LiteNetLib so I'll call it LiteNetLibCompiled

<img src="https://i.gyazo.com/8089cf4f7ff10082a707b4353e156da5.png" width=600>

## 4
Go to where the project was created using file explorer and find the file called "Class1.cs" and delete it

<img src="https://i.gyazo.com/4665c7b5d8f495af2152d5d3941de234.png" width=600>

## 5
Next, create a new folder for containing the source files of the transport you are compiling. For this example, I will call the folder "LiteNetLibTransport"

<img src="https://i.gyazo.com/26eee960dffabc2fc71053b96b68fc68.png" width=600>

## 6
After you make that folder, extract the source files from the transport into it. Be sure to only transfer the transport files and not the unity plugin!

<img src="https://i.gyazo.com/e328f05dabe6bf3273acfa867323b763.png" width=600>

## 7
Once you extracted the transport files into that folder, head back into visual studio. Class1.cs might still show up so you can re-delete that, and then import the transport folder we made.

<img src="https://i.gyazo.com/9ac05696a212d462a9b66bc45d48cd6f.gif">

## 8
On the right side, right click References and click add. Go to the browse tab and click the browse button. Locate LRM.dll from the server files and import that as a reference.

<img src="https://i.gyazo.com/0894cde494074a80d6e72817d6e2d187.png" width=600>

## 9
Now, you might've noticed that there are still alot of errors in the project. That is completely normal as the transport expects it to be in unity.
This is also where you need to configure the transport. If there are any variables on the transport you want to change, change them in the source.
Then comment all the lines that will not be needed and ones that are related to unityengine references.

Before:

<img src="https://i.gyazo.com/1c69beac5045747f593092f5e2469d64.png" width=600>

After:

<img src="https://i.gyazo.com/16eba5a64c8d5b4893614faf178218f9.png" width=600>

## 10
Try to leave lines that may be required by the transport left alone, just remove the ones not needed. Such as log messages:

<img src="https://i.gyazo.com/6d9c5fedb22cf0ecf99cea0cd6387d01.gif" width=300>

If there are any references to Channels.DefaultReliable, change that to just 0. And change Channels.DefaultUnreliable to 1.

<img src="https://i.gyazo.com/96728f0cdfd2f9776fa17bf6a3638968.gif" width=300>

If there are any references to enabled, that is a monobehaviour variable, so just remove them completely or replace them with "true".

<img src="https://i.gyazo.com/12b0d8599c52472653df867e47890860.gif" width=300>

Lastly, and this one is important! Some transports support new/old mirror versions and have checks on their send methods for the defines. Simply remove the old one and delete the if statement checking.

<img src="https://i.gyazo.com/53daacac5bc7d9d947e0423eaf897499.gif" width=600>

## 11
After removing all the errors, we are good to build!

<img src="https://i.gyazo.com/a6df53a3b6d5358f4c763187566e9097.gif" width=300>

## 12
Take the compiled dll file and put it next to the server files.

<img src="https://i.gyazo.com/a863ffa9897a1975caf1c7320e3bfdaa.png" width=300>

## 13
Next, open up config.json and change the TransportDLL to be the name of the dll file we just made. Also change the TransportClass field to the name of the transport script (Make sure to include namespaces!)

<img src="https://i.gyazo.com/0eed6c3906d3d8e7ac4e7b7a9052fe27.png" width=600>

## 14
Start the server and make sure there are no issues! As you can see here, theres nothing so were good to go.

<img src="https://i.gyazo.com/58723449102f1ab608881c08d666d116.png" width=600>

## 15
Last step is import the transport into unity (NOT THE COMPILED DLL!!!) and add the transport onto the network manager along with LightReflectiveMirrorTransport. Assign the transport into the ClientToServerTransport field on LRMTransport.

<img src="https://i.gyazo.com/2337d2ea14167ff6b2736aae388a6e79.png" width=600>

And thats it!
You just compiled a transport for it and got it going!
(If you have any issues with it connecting and not receiving data, make sure you have the latest server/unity transport)