**Please consider using the update site as installation method as it will help you keep the plugin up to date.**

In case you can't use the provided Update Site (network limitations is the most common reason) these are the steps you can follow to install _Natural_.

1. Download the latest feature archive from the [downloads section](https://github.com/rlogiacco/natural/downloads). 

--Xtext--
2. In Eclipse open the plugin installation dialog **Help** > **Install New Software...** and add the Xtext update site to your list **Add...** using `http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/` as location.
![Install dialog](http://i1051.photobucket.com/albums/s428/rlogiacco/install.png)

**Select Xtext version 2.3.1 or higher** 
--Xtext--

--Natural-- 
3. In the same installation dialog **Help** > **Install New Software...** add the Ecplise BDD archive **Add...** > **Archive...** and select the downloaded file. 
--Natural

4. Select the features you want to install from the only available category and make sure the _Contact all update sites during install to find required software_ option is ticked

5. Restart Eclipse when prompted and then answer `Yes` when prompted to add the Xtext nature to your projects hosting BDD definition files.