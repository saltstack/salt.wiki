One of our application servers, particularly app10 hosts various services used mainly by the financial department and Designers team. Those services are:

# **1. Newsletter**

Our newsletter uses the domain ```services.tripsta.net``` in order to serve various images. These images are stored in our glusterfs system which is mounted on all app servers (including app10). An nginx virtual host is configured on our frontend servers where its "document root" is pointing to the glusterfs folder containing the images ( /srv/shared/newsletter)

**Configuration**  
The designers are using app10 in order to upload images for the newsletter hence a mechanism is setup in order to have access on the relevant server. The configuration is as follows:

* A local system user ```newsletter``` is found on app10.
* An rsa pair is already present. The private key is disclosed on all designers (so they can access the server) and the public key is inserted in authorized_keys of ```newsletter``` user.
* A "sym linked" folder called ```UPLOAD_HERE``` in the home directory of ```newsletter``` user pointing to ```/srv/shared/newsletter/``` is used for uploading any files.
* the ownership of all files within the glusterfs folder ```srv/shared/newsletter/``` is owned by the user ```newsletter```.

**NOTE: If you try to view the files from another server, by accessing the aforementioned shared folder in gluster,you will noticed that the owner of the files is represented with numbers. That is the user_id. This is normal since the ```newsletter``` user is only present on app10 hence all other apps are not aware that the specific user_id translates to user ```newsletter```.**

# **2. GDS Sales Report**


Invoices: