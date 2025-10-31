# TLDR

Message the IT team to get a Webhook url and add it to your Github repo. The Webhook will only look for changes in a branch named 'prod'.

# Setting up Webhooks in Github

Tell GitHub to post Webhook events for your repository to Smee (which ultimately means Jenkins will receive them).

Go to the settings tab for your GitHub repository, then Webhooks, and then click “add webhook”.

Next, configure the Webhook:
- Paste in the “smee” URL you copied from the step above.
- Choose application/json as the content type
- Tell it to send everything (you can pick and choose what events, but I just did that as simpler).
- Press Add Webhook (or update)

It should look something like this:

<img width="1074" height="904" alt="config2" src="https://github.com/user-attachments/assets/b4cb32ea-6410-4acd-99c8-9358257d9e98" />

The Webhook should be flowing now. You can make a change to your 'prod' branch of the repository, ask for the IT team to confirm that the changes are reflected on the server.
 