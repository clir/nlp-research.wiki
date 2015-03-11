### Set up ClearNLP on your ainos profile
> *** You will no longer need your own ClearNLP jar files once the shared library is set up.

    1. ssh ACCOUNT at ainos.mathcs.emory.edu

    2. cp ~henryyhc/share/* .

    3. cd scripts

    4. vim template.slurm

    5. Change the value of USERNAME to your account name

***
### How to submit task to ainos

***
### (Optional) Set up ssh profile fingerprint: ssh with no password

**On your local machine**

    1. cd ~/.ssh #(mkdir ~/.ssh if directory does not exist)

    2. ssh-keygen -t rsa #(hit enter all the way with no input)

    3. cat id_rsa.pub

    4. Copy all fingerprint info that Step 3 gives

**On ainos**

    1. ssh ACCOUNT at ainos.mathcs.emory.edu

    2. cd ~/.ssh #(mkdir ~/.ssh if directory does not exist)

    3. vim authorized_keys

    4. Paste the all fingerprint info copied from your local machine

    5. chmod 700 ~/.ssh

    6. chmod 640 ~/.ssh/authorized_keys