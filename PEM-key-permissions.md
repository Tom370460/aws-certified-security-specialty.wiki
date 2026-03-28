When performing SSH into any machine using PEM keys, it is important to note that the permission for the key file cannot be too open and should only be read-writable by you only. This is the error that might come up

<img width="1118" height="328" alt="Screenshot 2026-03-23 215120" src="https://github.com/user-attachments/assets/0428e7b0-422c-428e-93d9-6790bbaa1883" />
 

To fix this on Linux, it is fairly simple as you only need to run chmod 600 or chmod 400 on the key file. However, since there are no chmod equivalent on Windows, the permission needs to be change manually on file explorer. In the security tab of the file, make sure that the  only person granted access to the file is you, the owner of the file. Also disable all inherited permission.


<img width="761" height="509" alt="Screenshot 2026-03-28 175623" src="https://github.com/user-attachments/assets/3678c65a-dd54-43a0-9dca-dab1cdae6181" />

Afterwards, when running the SSH command using the key file, there  should be no error 

<img width="1040" height="247" alt="Screenshot 2026-03-23 215645" src="https://github.com/user-attachments/assets/85a9b3b3-ceea-4d1a-80d0-07fc29f0c213" />
