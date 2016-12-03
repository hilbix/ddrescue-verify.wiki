> This is not ready today,but it hopefully is a pointer in the right direction.
>
> Sadly I have not yet found a way to support `ddrescue`.
> However there is a way to pull the image and then use `ddrescue-verify` to verify the result.
>
> Note that I will improve this as soon as I need it.

# Working with remotes

Here is the situation:

- You have a local machine with plenty of storage.
- You have a remote machine which is somewhat broken.
- The link to the remote is not exactly stable, so there may be interruptions any time
- The filesystem on the remote is so broken, that it no more mounts, so using `rsync` and similar does not work
- You want to take an image of the remote drives, before you try to repair.

Here is how it works:

- Boot the machine into some rescue system which offers `ssh` access
- That's enough to pull the image
- You need remote shell access and a statically compiled `ddrescue-verify` to verify the image on the remote

## Step 1

Pull the image using `sshcopydev`, see https://github.com/hilbix/sshcopydev

## Step 2 (missing for now)

Create a dummy ddrescue compatible logfile (sorry, this step is missing)

## Step 3

Use `ddrescue-verify` to verify the image on the remote

## Step 4 (missing)

Pull the differences
