# POS-IT Team Requirements

1. The POS system shall be containerized and deployed on the .11 server.
2. The .11 server shall allow exclusive access to port 12500 for the POS system.
3. The .11 server shall have a Jenkins instance that fetches the POS code from Github when a webhook is triggered.
4. The webhook shall respond to push events going to a branch called "prod".
