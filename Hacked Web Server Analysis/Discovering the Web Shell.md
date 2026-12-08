# Discovering the Web Shell

## Finding the Shell Installed on the Server

Shell is a script that transfers the rights to the installer on the server it is installed on. `c99`, `r57` is one of the most popular shells known. In this section, we will talk about PHP shells.

If we take a look at the shell example, which allows running a simple command, it is seen that it runs the `system()` function outside of ordinary commands.

Below is a screenshot of a simple PHP shell.

<img width="314" height="165" alt="image" src="https://github.com/user-attachments/assets/91d5f152-99de-4bbb-8132-7acd6a11cbd0" />

In this case, if the files that call the `system()` function in the server are extracted, the malicious file can be found more easily among hundreds of files.

With the command below, all files that call the system function under the `/var/www` directory are scanned.

**Command:**

```bash
grep -Rn "system *(" /var/www
```

<img width="460" height="63" alt="image" src="https://github.com/user-attachments/assets/c68b62ff-03c0-4db4-9d3e-f11461f79e85" />

When a different PHP shell is examined, it is seen that the `shell_exec()` function is preferred instead of the system function.

<img width="842" height="182" alt="image" src="https://github.com/user-attachments/assets/31cf4015-cd97-492e-b6c8-e1173e0f7180" />

As mentioned before, `shell_exec()` and `eval()` functions also stand out when paying attention to the different functions used.

In other words, the `shell_exec` and `eval` functions should also be scanned while searching for the shell.

<img width="846" height="138" alt="image" src="https://github.com/user-attachments/assets/73c84cf6-d73a-48a4-aa96-d752ae4c31f9" />

When PHP shells are examined, it is observed that they generally contain parameters such as `passthru`, `shell_exec`, `system`, `phpinfo`, `base64_decode`, `edoced_46esab`, `chmod`, `mkdir`, `fopen`, `fclose`, `readfile`, `php_uname`, and `eval`. For this, it is possible to find the shells in the server in a scan performed with the command given below.

```bash
grep -RPn "(passthru|shell_exec|system|phpinfo|base64_decode|chmod|mkdir|fopen|fclose|readfile|php_uname|eval) *\(" /var/www
```

<img width="847" height="234" alt="image" src="https://github.com/user-attachments/assets/554d95e4-aadf-49bc-89a0-a07ba60f2307" />

## Shell Hide Methods

In order not to be caught in the firewall by the system administrator or while uploading files, attackers apply some shell hiding methods. In this section, we will discuss these methods.

### Remote Summoning

In this method, the shell is not actually hosted on the target server. The codes belonging to the shell from another address are pulled and run on the target server.

<img width="595" height="131" alt="image" src="https://github.com/user-attachments/assets/d462e8c2-bab4-427a-abb8-08395d7d9b09" />

### Encrypted Code

By encrypting the code of the shell, the firewall, if any, is tried to be bypassed it.

<img width="842" height="59" alt="image" src="https://github.com/user-attachments/assets/b6ced71d-8201-4e21-8fd0-515bc9da1a01" />

### Hiding in Picture

Here, the malicious code is placed in the exif information of any image, and the code is run by reading the exif information of the image with PHP.

First, the desired codes are placed in the exif information of the image with the help of `exiftool`. The screenshot of the image whose "exif" information has been changed is given below:

<img width="765" height="116" alt="image" src="https://github.com/user-attachments/assets/37cf68cb-68d8-4be8-8264-75c59caa653e" />

<img width="764" height="307" alt="image" src="https://github.com/user-attachments/assets/8faa9970-bd8b-4fa0-a572-bb73393181f3" />

Then PHP code is written to read the exif information from the image.

<img width="705" height="69" alt="image" src="https://github.com/user-attachments/assets/31c11591-7802-42cd-816e-2ba864f90d97" />

Firewalls can be bypassed with such hiding methods. When it comes to finding the shell, it is not very difficult by searching the files on the server one by one with the help of `grep`. But apart from the functions mentioned earlier, it will be necessary to scan the `exif_read_data()` and `preg_replace()` functions.

As can be seen above, the encrypted shell, the hidden shell in the picture, and the remotely called shells have all been located.
