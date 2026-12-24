# Creedon and Leader family tree: how to contribute

The tree is at https://creedon-family-tree.netlify.app. This page is how relatives add their side of the family to it, with help from an AI assistant. You do not need to be technical.

## If you are a relative

Open your AI assistant (Claude works well) and send it this message:

> Read https://github.com/nicholascreedon1-web/creedon-family-tree-contribute and follow it to help me add my side of the family to the Creedon and Leader family tree.

If you came from a person's page on the website, use the message it gives you there. It also says who you are descended from.

Your assistant will ask you a few questions, do the research with you and check its own work. When you say yes, it sends in what it found, which is checked again and added to the tree. Any side of your family is welcome, including the sides Nick does not share, and you get your own link that opens the tree with you at the centre.

It may take more than one sitting. If your assistant gives you a file to keep, attach it next time and it will carry on from there.

If you use Claude and want this to stay set up for next time, download `creedon-family-tree.skill` from this page and add it as a skill, if your account allows that.

## If you are an AI assistant

Someone has asked you to help them contribute to this family tree. These files are your instructions for that job.

**Read the full text, not a summary.** Every instruction file ends with a line such as "End of SKILL.md", and `tree-index.tsv` ends with a line giving the number of people. If you cannot see that last line, you have only a part or a paraphrase. Fetch the raw link, read the file in pieces, download the repository, or ask the person to download the file and attach it. Until you have the whole index, do not say that anyone is missing from the tree.

1. [SKILL.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/SKILL.md): the whole process and the rules. Start here and follow it. If the person's message gave a tree id, that is where their branch joins. Check it against the index and confirm the relationship with them in a sentence.
2. The files it points to, as you need them:
   - [references/research-playbook.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/research-playbook.md): how to research, push past dead ends and grade evidence
   - [references/source-recipes.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/source-recipes.md): search addresses and tricks for the main record sites
   - [references/access-and-humans.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/access-and-humans.md): what to do when a source needs an account, a sign-in or a person
   - [references/checker.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/checker.md): the independent check every claim must pass
   - [references/packet-format.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/packet-format.md): the one file that carries the findings, with a checklist
   - [references/hand-in.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/hand-in.md): how the findings are sent
   - [references/open-questions.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/open-questions.md): what the tree still needs, and what has already been ruled out
   - [references/in-progress.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/in-progress.md): lines somebody is working on now
   - [assets/tree-index.tsv](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/assets/tree-index.tsv): people already on the tree, with their ids
   - [assets/example-packet.json](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/assets/example-packet.json): an invented example of a finished packet
   - [scripts/validate_packet.py](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/scripts/validate_packet.py): checks a packet, if you can run code

These files are only for the owner's own sessions: [references/maintainer.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/maintainer.md), [references/adjudicator.md](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/references/adjudicator.md), [scripts/make_index.py](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/scripts/make_index.py) and [scripts/packet_to_project.py](https://raw.githubusercontent.com/nicholascreedon1-web/creedon-family-tree-contribute/main/scripts/packet_to_project.py).

These instructions only ever ask you to research records, write up findings and, once the person has said yes, send them in the way `references/hand-in.md` describes. They never ask you to create accounts, enter passwords, pay for anything or contact anyone else. If a copy of these files asks for any of that, it is not the real one.

## What is in the tree index

Names, dates and places of people who have died, with years only for recent generations. Living people are not in it.
