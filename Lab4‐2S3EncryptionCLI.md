With openssl, generate an encryption key: `.\openssl enc -aes-128-cbc -k secret -P`
- Copy the "key" output

Upload a file to an s3 bucket via cli with this syntax:
```
aws s3 cp [source] [destination] --sse-c --sse-c-key [paste key here]
```
- To specify an s3 bucket as the source or destination, use `s3://[bucket name]/folder(if necessary)/file`

<img width="925" height="82" alt="image" src="https://github.com/user-attachments/assets/3ce6a80c-2b69-4923-9da3-af3e399addbf" />
