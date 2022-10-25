## Overview

When needed, we should rebase the branch of `dev` to keep our local source/branch up-to-date;


### Step 1

Get the latest updates from Git:

```bash
git fetch
```

### Step 2

Start rebasing your branch:

```bash
git rebase origin/dev
```

### Step 3 (If rebase fails)

If you didn't get a `Successful` message, you need to go through your files and choose between `Accept Incoming`, `Accept Current` and `Accept Both`. Remember that the option may interfere with the code you've done or the code in `dev`. If you're not sure, please ask for help.

Once all conflicts have been solved, run the following:

```bash
git add .
``` 

Then:

```bash
git rebase --continue
```


**NOTE:** Repeat step 3 whenever necessary 