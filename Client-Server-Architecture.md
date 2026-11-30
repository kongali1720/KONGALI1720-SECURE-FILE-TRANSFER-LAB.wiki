
Client-Server Architecture





Aspect	FTP	SFTP
Port	21 + data	22
Encryption	None	Full
Auth	user/pass	SSH keys/pass
EOF		
w Authentication.md << 'EOF'

Authentication

















bash
ssh-keygen -t ed25519 -C "lab@kongali1720"
ssh-copy-id user@host
Disable root login, disable password auth when keys used, AllowUsers.
