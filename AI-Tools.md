I've been tiptoeing into AI tools.

Early on, I hesitated because AI's output could be...creative. Examples:
- I have had CoPilot insist that a particular PowerShell cmdlet existed when it did not actually exist. This seems to be pretty common experience.
- I asked CoPilot to reformat some VBS code, only to have it delete half of the code.
- I have had CoPilot write Pester tests for me, only to find that some of them could not fail or would always fail due to assumptions the coding agent made.
- I have asked CoPilot to do some trivial thing to working code, only to watch it "think" for five or ten minutes and then give me back code with syntax errors.

The entire AI market is moving so quickly  best practices from 9 months ago are now obsolete. In just a couple of years, we've gone from "it's magic, just tell it what you want" to "you aren't prompting it right-use this 10-page prompt you can get from GitHub" to "you need code.md or skills.md files for every aspect of your project", "you need a bigger context window" and "the next version of the model will fix all of your complaints". The abilities of LLMs continue to improve but seem to be heading towards a plateau of similar abilities. LLM performance improves on cheaper hardware. Prices from the "big boys" go up.

Web search is now so broken that it's not really usable. Using AI tools is inevitable, even with its' imperfections. 

I have had better experiences with OpenCode than with CoPilot, so we will see.

I have tinkered with running LLMs locally on my ThinkPad, which has a fairly powerful AMD iGPU (for a laptop from 2023) and 64 GB of quick RAM. I've used LM Studio, ollama and OpenCode most successfully. (I also had an adventure trying to get things running under WSL2 and Podman/Docker. In short, the driver support and/or virtualization support doesn't seem to have been there. There doesn't seem to be much interest in a 3 year old iGPU from AMD or from the OpenSource folks). It runs OK natively on Windows. It is slow, but it is fine if you are not in a hurry. 

I did have a plan to buy a M5 Pro MacBook Pro and just start running on that. The hardware pricing chaos in the market slowed down that plan. 