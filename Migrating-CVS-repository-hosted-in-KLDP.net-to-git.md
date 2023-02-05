# Introduction

This doc has been rewritten for one people who was planning to migrate CVS repo from KLDP.net to git based hosting service such as github/gitlab.com. Thanks again to all the people whom have been putting all the effort for maintaining KLDP.net archive. One day, I wanted to restore some of my old code snippets from code.google.com archive to github and kldp.net for some reason I don't understand. It seems to  be easy but the restoration of CVS repo in KLDP.net had some hiccups. So, Leaving the record of fighting of this for someone who had/will face same fighting that I had. :-)

I realized that probably the potential reader of this doc is old Korean developers. I'm regretting spending my time to write this doc in english. but hope this doc will be helpful for someone of English reader who has similar CVS-git conversion issue. If you are a Korean/ex-KLDP.net user, use translation tool in Chrome browser. :-)

# sample project in KLDP.net - ExmanIDE

The ExmanIDE was one of a project that has been maintained between 2002~2004 in KLDP.net CVS hosting space. The archive was still accessible from http://kldp.net/exmanide/ .

![](https://github.com/jooncheol/ExmanIDE/raw/main/screenshots/exmanide.png)

(What a classic Linux GUI look&feel!)



# Step 1 - Fetching the archive

ExmanIDE project in KLDP.net had
* CVS repository
* Moniwiki (I have no memory of the documentation here as I'm lazy man. It seems it has wiki template data only)
* Release files

As this document is only focusing on how to migrate CVS repo to git, wiki/release file restoration won't be mentioned here.

Untar exmanide-scmroot.tar.gz
```bash
$ curl -O http://kldp.net/exmanide/exmanide-scmroot.tar.gz
$ tar -xvf exmanide-scmroot.tar.gz
$ cd exmanide/ExmanIDE
$ ls
```
You'll see *,v files which is RCS archive files under exmanide/ExmanIDE folder. (Note that the CVS is sort of frontend of RCS)


# Step 2 - Prepare CVS restoration tools

## parsecvs

Unfortunately, this great tool also has chosen wrong git hosting service during the warring states period of git. The hosting service for parsecvs also now in behind of history. So, we have to restore this program from [Gitorious Valhalla](https://gitorious.org/). (Note: Author of this doc also had same mistake for his tizen-toys project known as [sentimental tizen sdk installer](https://github.com/jooncheol/sentimental-tizen-sdk-installer/wiki)) Open https://gitorious.org/parsecvs/mainline.git/ and find the snapshot tarball link of latest commit.

```base
$ curl -O "https://gitorious.org/parsecvs/mainline.git/?p=parsecvs:mainline.git;a=snapshot;h=HEAD;sf=tgz"
$ tar -xvf parsecvsmainline-HEAD-bc94e9f.tar.gz
$ cd parsecvsmainline-HEAD-bc94e9f/
```

Somehow, this tool has very deep dependency from the 'git' codebase. You need to take the time machine for finding the exact moment for parsecvs. Luckly, you have a good guide for time travel who has found right version of depending git branch by 5 times of binary search and build digging. Follow follow me.

```bash
$ cd ..
$ git clone git://git.kernel.org/pub/scm/git/git.git
$ cd git
$ git checkout v1.7.0
$ make # this will build libgit.a for you and parsecvs
$ cd ../parsecvs
$ make # this will serve you the parsecvs program
```

Now you just passed 1 mountain. Breath deeply and face to the next hurdle.

# Step 3 - build .git using parsecvs

Go to the extracted folder for your kldp.net project. You'll see many of *,v files which are RCS arhive (Revision control system).
the parsecvs tool read ,v files from the stdio and converts the cvs history to generated .git folder.

```bash
$ cd ..
$ mv exmanide/ExmanIDE ExmanIDE-cvs
$ cd ExmanIDE-cvs
$ find -name '*,v' | ../parsecvsmainline-HEAD-bc94e9f/parsecvs -p 1024
---snip---
Save:                              master .................*...    15 of    17
Save:                              master ..................*..    16 of    17
Save:                              master ....................*    17 of    17
$ ls .git
```

The journey of CVS restoration to git is done here. Let's finger cross and check the result.

```
$ cd ..
$ git clone ExmanIDE-cvs ExmanIDE
$ cd ExmanIDE
$ git log
```

All good? You are lucky! Ready for watching youtube on your Lazyboy chair. You can move jump to final step. Good bye!

(Note, I tried to find the parsecvs project's clone repo for the case Gitorious Valhalla fallen later. It seems a clone repo is available from https://github.com/jeffgarrett/parsecvs . I tested the snapshot tarball of parsecvs from the Valhalla only. So, I can't confirm if this clone repo works. Hope someone will try this oldies tool (but goodies) from the github clone repo later by reading this doc.)

# Step 4 - Convert broken Hangul (Korean character) in your code and version history.

I don't know and remember why but most of ,v file in this old project have combination of UTF-8 and EUC-KR Korean in code and version history in ,v files. It seems that I've written code in ko_kr.EUC-KR era when this project has begun. Then either my development environment or kldp.net hosting system has been switched to ko_kr.UTF-8 env. So, the revision control history in ,v were written in UTF-8 encoding korean strings and also the code itself has mixed UTF-8 and EUC-KR comment string. Looks like I'm facing the worst situation in this restoration journey. The iconv command won't goes well for you. Closed my eyes and use my Udon noodle in my head to try to figure out why I'm seeing '占쏙옙' in my terminal. If you also face this issue, you are lucky again as you have this doc. (or I'm the only guy who was lazy at restoring code archive when the closing of kldp.net has been announced. Also lazied at Korean encoding conversion duty about 15 years ago)

Write the conv.py for converting mixed Korean encoding files to UTF-8. (Probably better to use [chardet](https://github.com/chardet/chardet) but you can follow this quick and dirty way too)
```python
import sys
def conv_try(buf):
    try:
        return buf.decode('utf-8')
    except UnicodeDecodeError:
        return buf.decode('cp949')
    except:
        print('failed conversion')
        sys.exit(1)

b = open(sys.argv[1], 'rb').read()
buf = b''
out = ''
for x in b:
    buf += x.to_bytes(1, 'big')
    if x == ord('\n'):
        out += conv_try(buf)
        buf = b''
else:
    out += conv_try(buf)

sys.stdout.write(out)
```

Okay, now you have 1 more tool for this journey. Let's try!
```bash
$ cd ..
$ mkdir ExmanIDE-conv
$ cd ExmanIDE-cvs # which has ,v files and .git as well
$ for FILE in *; do echo $FILE; python3 ../conv.py $FILE > ../ExmanIDE_conv/$FILE  ; done
--snip-- # you 'll see some error due to images folder. Ignore it as we are lazy
$ cd ../ExmanIDE-conv
$ find -name '*,v' | ../parsecvsmainline-HEAD-bc94e9f/parsecvs -p 1024
---snip---
Save:                              master .................*...    15 of    17
Save:                              master ..................*..    16 of    17
Save:                              master ....................*    17 of    17
$ ls .git
$ git log
```

All good? I guess you can see Hangul characters well in your terminal. but probably you aware that the git log will show your KLDP.net id as Author information. This local git repo will have trouble at matching github/gitlab account and git revision history as it doesn't have email string. Here's my tip.

```bash
$ git filter-branch -f --env-filter "
    GIT_AUTHOR_NAME='Your name'
    GIT_AUTHOR_EMAIL='Your email'
    GIT_COMMITTER_NAME='Your name too'
    GIT_COMMITTER_EMAIL='Your email too'
  " HEAD
$ git log
```

All good? I guess so. Let' check out this converted local git repo again

Ah, This won't work if your KLDP.net CVS repo has other contributors too. I guess you need handicraft work by using 'git rebase'. Please share your experience later here.

One more tip - You probably aware that the ,v file (RCS) is text formatted archive. It means you can modify the revision history or the code before it's converted to .git folder. Have a fun. In my case, I was able to modify my old email address in the code to gmail.

# Final step - export to github

```bash
$ cd ..
$ git clone ExmanIDE-conv ExmanIDE-git
$ cd ExmanIDE-git
$ git log # check if every log is okay for your info
$ git remote remove origin # remove 'origin' remote which is ../ExmanIDE-conv
$ git remote add origin git@github.com:your-github-account/your-github-projectname.git
$ git branch -M main # nobody use master/slave in 21c. let's use main instead
$ git push -u origin main
```

Good job! Take a rest old 40s friend!