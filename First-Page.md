his project (like angular/angular) doesn't do simple merges.

IMPORTANT: Do not push GitHub's green "Merge pull request" button!

Instead, follow a procedure like this one. These notes are based on Ward's setup, and Kathy has followed them many times. Many other possibilities exist (e.g. see Using Git with Angular repositories), but this procedure is nice and simple.

If you've already set up your merge repo, go straight to Merge!

One-time setup: Create a repo just for merging

You probably already have a repo for editing, but create another for merging. You'll edit its local git configuration to make merging easier.

Clone the angular/angular.io repo, putting it into the same directory that contains your angular clone and any other angular.io clones you have.

cd ANGULAR-REPOS # In the directory that contains your angular repos
git clone https://github.com/angular/angular.io.git angular.io-MERGE