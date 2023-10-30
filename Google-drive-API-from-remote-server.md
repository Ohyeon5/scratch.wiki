# Google Drive API from remote server

SCP to the local computer, then uploading to gdrive is often a big pain.
Instead, we can use the gdrive command line tool. 

To install, follow the instructions in the <a href="https://github.com/glotlabs/gdrive">gdrive</a>.
* Remember to follow the instructions for the remote server. 
* Then, you can upload files to the drive using the following commands. 

1. First, find the drive id of the folder you want to upload to. </br>
```
gdrive drives list
```
2. Upload the file using the following commands.
```
gdrive files upload --parent [drive id] [filename] </code> </br>
gdrive files upload --recursive [foldername] --parent [drive id]</code> </br></br>
```
3.To specify the directory of the file, [drive id] can be replacd with the directory's URL's last part. 

## References 
* <a href="https://github.com/glotlabs/gdrive"> Command line application for interacting with Google Drive </a>
* <a href="https://wp.huangshiyang.com/how-to-upload-a-file-to-google-drive-from-the-command-line"> Example usage</a> 