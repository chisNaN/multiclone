# Github multiclone

:bulb: Requires ssh keys pair setup previously (with a gh host in your `~/.ssh/config` file)

### To clone all PUBLIC github repositories in a row

```bash
curl 'https://api.github.com/user/repos?per_page=100' | grep -iEo '"full_name": "chisNaN/[a-z0-9-]+"' | cut -d \" -f 4  | xargs -L1 -I {} git clone gh:{}
```

### To clone all your public & PRIVATE github repositories in a row

> You must set up an [access token](https://github.com/settings/tokens/new) before

```bash
curl -u chisNaN:YOUR_ACCESS_TOKEN 'https://api.github.com/user/repos?per_page=100' | grep -iEo '"full_name": "chisNaN/[a-z0-9-]+"' | cut -d \" -f 4  | xargs -L1 -I {} git clone gh:{}
```

Replace "chisNaN" with your github pseudo

___

### Remove all passwords file from a repo (any branches)

```bash
git filter-branch -f --tree-filter "find * -type f -name 'cred*' -delete -o -name 'pass*' -delete" HEAD --all
```
