Below are the major features which makes Debrjs different from other manual writing frameworks:

### What problem is Debrjs trying to solve?
1. For many software, the manual is written for one version. Developers who develop in a newer version will often be confused looking at this outdated manual. For example, in Meteor, the class name of the depedency package changed from Deps to Tracker.
2. Question and Answer sites such as Stack Overflow are a great resource when you are faced with a specific problem, however answers can quickly become outdated, especially with software that are under active development.
3. Q&A sites also suffer from too many answers for the same question, or duplicate questions.
4. Wiki sites are great at introducing and giving an overview of a feature, however, are not meant for solving your problem efficiently. In the best cases, answers which relates to all the versions are clumped into one long text, which developers may find hard to extract the information they need. They, too, suffer from outdated information.

### How does Debrjs solve these problems?
1. Version-aware
	a. Each answer has an version range - you must specify which versions your answer is valid for
	b. Questions with out-of-date answers are highlighted so contributors can quickly provide a more up-to-date answer, or if the old answer is still valid, extend the version range of the current answer.
	c. Each answer should be self-contained, thus a user shouldn't need to refer to other answers.
2. Wiki-style - Only one answer for each question at that version - prevents too many segmented answers - encourage community to build something ***together***
3. QA-style - Debrjs aims to produce a manual for getting things done, to solve a specific problem, not simply a guide. So every entry must be a question. Thus, instead of 'Installing Meteor', it should be 'How do I install Meteor?'.

### Other *bonus* features
1. **Relevant Bookmarks** - You can bookmark both the question and/or the answer, whichever you find the most relevant.
2. **Open-source** - Debrjs is licensed under GPL V3, which requires distributors of the code and/or any derivative work to be licensed under the same terms. This is an effort to promote more open-source projects.