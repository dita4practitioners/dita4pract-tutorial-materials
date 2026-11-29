# DITA For Practitioners Tutorial Materials

Contains the source content and worked examples for the DITA for Practitioners tutorials, including the end-to-end authoring tutorial.

This project contains the step-by-step worked example reflecting each step in the tutorial. 

Major steps are represented by branches, one for each major step. Within each step, the individual steps are identified by git tags, i.e. branch "step-01" has all the commits that make up tutorial step 1, while each commit within step 1 is tagged as "step-01.01", "step-01.02", etc.

You can use these branches and tags to check out the repository to any point in the tutorial.

The head commit on the main branch reflects the final state of the tutorial.

## Starter files for the authoring tutorial

The directories at the root of this project mirror the tutorial's `pubs` directory. Copy
each file to the same relative location under your own `pubs` directory.

| Path | Tutorial step | Notes |
|---|---|---|
| `intro-to-aikido/topics/graphics/*.jpg` | Step 5 and later | Graphics for the technique topics. |
| `ditavals/icons/beginner-icon-01.gif`, `expert-icon-01.gif` | Step 17 | Icons for flagging. |
| `intro-to-aikido/topics/katatedori-shihonage.dita` | Step 14 | Starting version of the topic, before any content references. |
| `intro-to-aikido/topics/yokomenuchi-shihonage.dita` | Step 15 | Starting version of the topic, before any content references. |
| `complete-example/` | End of tutorial | A complete `pubs` directory as it stands after the Epilogue. |

The two starter topics use image key references in the `image` key scope set up in
Step 13.a. Add these key definitions to
`intro-to-aikido/topics/graphics/aikido-graphics-keydefs.ditamap`:

```xml
<keydef keys="katatedori-shihonage-01" href="katatedori-shihonage-01.jpg" format="jpg"/>
<keydef keys="yokomenuchi-01" href="yokomenuchi-01.jpg" format="jpg"/>
```

Add a topic reference to `yokomenuchi-shihonage.dita` as a child of the topic reference to
`aikido-techniques.dita` in `intro-to-aikido.ditamap` so that it is included in the
generated output.

In `complete-example/`, the conditional "Beginner" and "Expert" phrases from Step 17.a are
in the title of `intro-to-aikido/topics/aikido-techniques.dita`, not in a navigation title
in the map. A navigation title on a topic reference to a topic that has its own title is
ignored unless the topic reference has `locktitle="yes"`.

In `complete-example/`, all the attack and throw text the technique topics have in common
is factored out into reusable phrases in
`common/techniques/topics/aikido-technique-descriptions.dita`. Build it from the
`complete-example` directory, for example:

```
dita -f html5 -i intro-to-aikido.ditamap -o out/intro-to-aikido
dita -f pdf -i aikido-introduction-book.ditamap -o out/aikido-introduction-book \
  --filter=ditavals/deliverable-pdf.ditaval
```

## Using git work trees to compare tutorial steps

One interesting way to explore the tutorials is to use the git worktree feature (available since early 2020 versions of git) to check out different steps into separate directories, making it easy to compare two states in the tutorial.

For example, to create separate directories for steps 1 and 2, use these git commands, having cloned the repository initially.

```
% cd ~/workspace/dita4pract-tutorial-materials
% git worktree add ../tutorial-step-01 step-01
% git worktree add ../tutorial-step-02 step-02
```

This will create the directory `~/workspace/tutorial-step-01`, checked out to branch `step-01` and the directory `~/workspace/tutorial-step-02`, checked out to branch `step-01`.

You can get the list of work trees using the `git worktree list` command:

```
% cd ~/workspace/dita4pract-tutorial-materials
% git worktree list
/Users/ekimber/tutorial-step-01 136c7f3 [step-01]
/Users/ekimber/tutorial-step-02 4a6c52e [step-02]
%
```

All the work tree directories are associated with the git history managed in the initial clone directory (`~/workspace/dita4pract-tutorial-materials` in this example), so there is only one clone of the remote repository.

You can delete unwanted work trees using the `git worktree remove` command:

```
% cd ~/workspace/dita4pract-tutorial-materials
% git worktree remove ../tutorial-step-01
% 
```

This will delete the worktree directory if there are no uncommitted changes in the directory.