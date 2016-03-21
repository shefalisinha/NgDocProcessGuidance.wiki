<span>Dev Guide guide for authors</span>

<span>DRAFT</span>

<span>How to write a Developer’s Guide topic page.</span>

<span></span>

<span>The Dev Guide purpose is to lead the developer-reader to a feeling of pleasurable competence in Angular2\. It does not strive to be comprehensive nor reveal every capability of the product.</span>

<span></span>

# <span>The Reader</span>

<span>The Dev Guide has a target reader.</span> <span class="c0">You are not the target reader</span><span>. The target reader ...</span>

<span></span>

*   <span>is a competent, front-end JavaScript application developer with 1-2 years of JavaScript</span>
*   <span>would like to use Angular 2 if it seems useful and easy enough to learn</span>
*   <span>would like to be your friend and treat you to a beer</span>
*   <span>is busy with a day job</span>
*   <span>will read the guide by choice in his/her own free time</span>
*   <span>wants to put Angular 2 to practical use as soon as possible</span>
*   <span>is more likely to be building a business application than a mass-market product</span>
*   <span>either lacks computer science training or has forgotten most of it</span>
*   <span>is marginally interested in architectural purity</span>
*   <span>does care about doing things “the right way”</span>
*   <span>would happily accept guidance on what “the right way” is.</span>

<span></span>

<span>Now imagine that you are face-to-face with this reader in a conversation about Angular 2.</span>

<span>You’d want your side of the conversation to be friendly, practical, plain spoken, fun, and easy to consume in short doses. Write your chapter with that conversation in mind.</span>

<span></span>

<span>We’re not talking down to the reader. Although the target reader is not you, you should be interested in this guide too and have a good time reading it.</span>

<span></span>

<span>The</span> <span class="c18">primary</span> <span>reader has limited-to-no TypeScript experience but is willing to read examples in TypeScript and hopes to learn it.</span>

<span></span>

<span>An important</span> <span class="c18">secondary</span> <span>reader has no TypeScript experience and intends to write only in ES5.</span>

<span></span>

<span>The reader probably has Angular 1 experience but we will not assume that and we should avoid references to Angular 1\. A serious mapping between the two products is a great idea but out of scope for the Dev Guide. If we decide that we really must compare an Angular 2 technique to something in Angular 1 we will should do so only in a brief aside.</span>

# <span>Preparing to Write</span>

1.  <span>Open the</span> <span class="c8">[Chapters folder](https://www.google.com/url?q=https://drive.google.com/open?id%3D0BxgtL8yFJbacfjJ6VHZ3ZmFGd2JiTktIM2tKMjRvUGdwdm9lU2o2dXFGQWlMUXVJU1pORXc&sa=D&ust=1458568840408000&usg=AFQjCNE2TEyfTQy5M9hghwVuFtRLX8i2ZA)</span><span>.</span>
2.  <span>Find your chapter.</span>
3.  <span>If you can’t find it, make a new chapter</span>

1.  <span>Right-click on the</span> <span class="c8">[Chapter Template doc](https://www.google.com/url?q=https://drive.google.com/open?id%3D1cXxrBHjjJZmxDATb1O8voVheH5Wn4uhwpHLFVvN-Tuk&sa=D&ust=1458568840410000&usg=AFQjCNHV-ui7T7M-QFlv6sZoBkL8YyacJQ)</span><span>.</span>
2.  <span>Select</span> <span class="c0">Make a copy</span><span> of the Chapter Template document.  </span>
3.  <span>Rename the title of your document to the title of your chapter.</span>

<span></span>

<span></span>

# <span>Chapter structure</span>

*   <span>Begin with a</span> <span class="c0">high-level statement of purpose and value</span><span>. Readers must  know why they are reading this chapter within a sentence or two.</span>
*   <span>Follow with a chapter</span> <span class="c0">road-map</span><span>. Readers should know what they will learn before they’ve scrolled the page. A finished roadmap should hyperlink to the chapter subsections.</span>
*   <span class="c0">Tell a story</span><span> from start to finish.</span>
*   <span>Speak</span> <span class="c0">conversationally</span><span>. We (the author and the reader) are traveling together through the story.</span>
*   <span>The story should flow in</span> <span class="c0">small chunks</span><span>.</span>
*   <span>Each chunk</span><span class="c0"> starts with a problem</span><span> followed by an illustration of that problem, then a solution, and from there to a short explanation of that solution. Then lead “naturally” to a successor problem.</span>
*   <span class="c0">Start</span> <span>from the most simple and compelling application problem and graduate to harder problems. The chapter is a winner if it seems like each new problem and solution is as easy as the one before.</span>
*   <span class="c0">Avoid</span> <span>digression into corner cases and all the cool things that the feature can do. Until you find a clear and simple scenario for a capability, don’t try to explain it in the DevGuide. Ask an Angular core team member for help in finding that compelling scenario.</span>
*   <span class="c0">Prefer</span> <span class="c18">problems+solutions</span><span> to</span> <span class="c18">concepts</span><span>. Let the concept emerge from the solution. Give the concept no more than the necessary “elevator pitch”.</span>
*   <span class="c0">Do not</span> <span>start with architecture or technology</span>
*   <span class="c0">Do not</span><span> </span><span>engage in lengthy architectural discussions unless your chapter is a chapter on architecture ( which few are).  

    It is ok to have</span> <span class="c0">an architectural review near the end</span> <span>in a clearly marked section for this purpose.  The reader can chose to opt out at that point. We’re trying to get the reader productive as quickly as possible and lots of theory up front gets in the way.</span>

<span></span>

<span>If you’ve told the story well, the readers will beg to know the architecture. Tell them then, not upfront.  
</span>

*   <span>Conclude with a summary of</span> <span class="c0">key points/take-aways</span><span>.</span>
*   <span>Point to the recommended</span> <span class="c0">next step</span> <span>in the learning path</span>
*   <span>We encourage appending a separate “</span><span class="c0">Resources</span><span>” or “Learn More” section at the bottom of the chapter.</span>

## <span>Identifying Goals</span>

<span></span>

<span>A good goal highlights the reader’s need in a sympathetic way.</span>

<span></span>

<span class="c0">Good goal</span><span>: We will display information to users and receive their input.</span>

<span></span>

<span class="c0">Bad goal</span><span>: You will learn about Form Template syntax</span>

<span></span>

<span>This is bad because it ignores the user’s perspective and boasts about our libraries. The “You” in this sentence creates an unpleasant and unnecessary distance between the author and the reader.</span>

## <span>Outlining your chapter</span>

<span>State the theme for the chapter.  This helps others reviewing your chapter compare the content you create against the goal.  If appropriate, this may appear in the final text as a way to prepare the reader for what they'll know by the end of the chapter.</span>

## <span class="c19">Create an outline of concepts that build toward the final goal.  Outline should not appear in final text but this is for you to ensure your ideas flow in a logical order and can be easily understood by folks who aren't familiar with the topic.</span>

<span></span>

<span class="c0">Programming Language:</span><span> Write your concepts and examples for a TypeScript audience first and then create the second version for JavaScript (ES5) later.  The Dart version will be written by Google folks on the Dart team once your TypeScript and ES5 versions are completed.</span>

<span></span>

<span class="c0">V</span><span class="c0">ocabulary:</span><span> We must present a single set of terminology for concepts, processes, entities, etc. in the world of Angular.  We have a</span> <span class="c8">[glossary doc](https://www.google.com/url?q=https://docs.google.com/document/d/1ESeNs7u_2X5Mfz06B7n6Lw3gLtCW695ouzO-YXNTyew/edit%23heading%3Dh.u8is6ot6n9md&sa=D&ust=1458568840423000&usg=AFQjCNGFtRKnk_ekTGwFSm57WEpfhxBhnA)</span><span> with the canonical list of terms and definitions used throughout documentation.  Please read this before starting.  Feel free to add and amend terminology here, but request a review on your addition before considering it complete.</span><span> </span>

<span></span>

<span class="c0">Avoid jargon</span><span>. Look for a more familiar term drawn from everyday life.</span>

<span></span>

<span>We agree that a technical term</span> <span>can be</span> <span>more concise and precise to those who know that term (e.g. “pub/sub” or “Separation of Concerns”). It is ok to to relate your simpler language to a technical term or pattern</span> <span class="c18">in an aside</span><span>.</span>

<span></span>

<span class="c0">Introductory paragraphs</span><span>:  Give readers necessary background and set the context for the chapter.</span>

<span>For each concept</span>

*   <span>Use asides</span><sup>[[a]](#cmnt1)</sup><sup>[[b]](#cmnt2)</sup><span> to:</span>

*   <span>I</span><span class="c2">ntroduce theory</span><sup>[[c]](#cmnt3)</sup><span class="c2"> to explain goals</span><span> </span>
*   <span>T</span><span class="c2">alk about why Angular is designed this way</span><span> </span><sup>[[d]](#cmnt4)</sup><sup>[[e]](#cmnt5)</sup>
*   <span class="c0">Describe the</span> <span class="c0">[additional] benefits</span><span> users get by following these recommendations</span>

*   <span class="c2">Conclude with an example to make the concepts concrete</span><span>. Start with an example</span><sup>[[f]](#cmnt6)</sup><span> to make the problem concrete.</span>

<span></span>

<span>End a section with suggestions on where to go next for additional learning.</span>

<span></span>

# <span class="c0">Writing Style</span><span> </span>

*   <span class="c0">Prefer</span> <span>active voice. "Angular updates the DOM" is better than "The DOM gets updated" because it makes Angular feel less magical. Using specific components/services as the actor in your sentence is even better.</span>
*   <span class="c0">Do</span><span> use "</span><span class="c0">we</span><span>" and "</span><span class="c0">us</span><span>,"</span> <span class="c2">"you," etc?</span>
*   <span>Prefer present tense</span><span>.</span><sup>[[g]](#cmnt7)</sup>
*   <span class="c0">Avoid</span> <span>gendered languages – use they/them/their over he/she. A tool called "</span><span class="c8">[Alex](https://www.google.com/url?q=http://alexjs.com/&sa=D&ust=1458568840433000&usg=AFQjCNGPROG1dO9RDHgGg9Sx8cSlZ0u7-A)</span><span>" can help you find problems with gendered language.</span>
*   <span class="c0">Avoid</span> <span class="c8">[weasel words](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Weasel_word&sa=D&ust=1458568840434000&usg=AFQjCNEkeshphf51DZ0wiDaXgdUrYQyVQQ)</span><span> and clichés like "usually"</span><sup>[[h]](#cmnt8)</sup><sup>[[i]](#cmnt9)</sup><span> (describe how often, or when/why things differ), "it can be said that" (adds no meaning), and "probably" (weakens meaning). You can use</span> <span class="c8">[write-good](https://www.google.com/url?q=https://github.com/btford/write-good&sa=D&ust=1458568840434000&usg=AFQjCNGXTxMe6Um9LTbFeabweo-k_5o4KA)</span><span> to check for these problems.</span>
*   <span>When writing recommendations for “best practices”,</span> <span>use the words</span><sup>[[j]](#cmnt10)</sup><span>:</span>

*   <span>“</span><span class="c0">Do</span><span>”  - should almost always follow; you better have a great reason not to</span>
*   <span>“</span><span class="c0">Consider</span><span>” - strongly preferred; deviate when you have a decent reason</span>
*   <span>“</span><span class="c0">Do not</span><span>”  - should almost never do this; you better have a great reason.</span>
*   <span>“</span><span class="c0">Avoid</span><span>” - strong aversion; deviate when you have a decent reason</span>

<span></span>

<span>If a recommendation is weaker than these verbs convey,</span> <span class="c0 c18">it isn’t really a recommendation</span><span>. Don’t bother listing it among “best practices”.  
</span>

*   <span>All recommendations must include a “</span><span class="c0">why</span><span>”. You can reference outside material that you’ve summarized in a sentence.</span>
*   <span>All recommendations must include at least one</span> <span class="c0">example</span><span>.</span>

<span class="c0"></span>

<span class="c0">Languages names</span>

<span>Always use the full name of a programing language, not its acronym. Write  “TypeScript” not “TS”.  Write “JavaScript”, not “JS” or “ES5”.  The acronyms “CSS” and “HTML” are ok.</span>

<span class="c0"></span>

# <span>Graphics</span>

<span>[TBD]</span>

<span>Favor simple flat geometric shapes without shadows or gradients</span>

<span>Backgrounds and borders from a limited pallette [TBD]</span>

<span>Avoid diagrams with more than 5 boxes</span>

<span>One- or two-word centered labels are best</span>

<span>The typeface for code is</span> <span>consolas</span><sup>[[k]](#cmnt11)</sup><sup>[[l]](#cmnt12)</sup>

<span>The typeface for text is</span> <span>arial</span><sup>[[m]](#cmnt13)</sup>

<span>No trademarked images or icons</span>

<span></span>

# <span class="c0">Coding Style</span>

<span></span>

<span>Every code example in a document must be supported by unit tests.  Every build of Angular will run those tests, ensuring that we have valid code in docs for every release.</span>

<span></span>

<span>File names must be in all lower case. Use dashes to separate words, e.g,</span> <span class="c17">hero-editor-component.ts</span><span>.</span>

<span></span>

<span>Code snippets and examples use 2 spaces (not tabs) for each horizontal indentation level.</span>

<span></span>

<span>Vertical white space improves readability. Use it plentifully although no more than 2 lines of whitespace at a time.</span>

<span></span>

<span>Comments are fine when they focus the reader’s attention and explain the unobvious</span>

<span></span>

<span>Good comments:</span>

<span class="c13">// The application fails silently if we omit the next line</span>

<span class="c13">// TODO: re-factor into a separate service</span>

<span class="c13">// Simplistic way to break the fizzbuzz into smaller bongle-dogs</span>

<span class="c13">// Demo only. Insecure. Don’t do this in production code</span>

<span></span>

<span>Bad comments:</span>

<span>        </span><span class="c13">// Sets the foo property</span>

<span></span>

<span>[more coding style guidelines coming]</span>

<span></span>

<span></span>

# <span>Chapter</span> <span>Statuses</span>

1.  <span class="c10">Draft: You've started!</span>
2.  <span class="c10">In Review: You've completed your content in TypeScript</span>
3.  <span class="c10">User Validated: One or more novice reviewers have provided feedback on the chapter.</span>
4.  <span class="c10">TypeScript Complete: Your reviewer and you agree content and flow are right.</span>
5.  <span class="c10">JavaScript In Review: The JavaScript version is ready.</span>
6.  <span class="c10">JavaScript Complete: Your reviewer and you agree content and flow are right.</span>
7.  <span class="c10">Published.</span>

<span></span>

<span>We’ll start work on the Dart port as soon as the draft is TypeScript Complete.</span>

## <span>Porting to the other languages</span>

*   <span>Port your examples and their tests to JavaScript (ES5)</span>
*   <span>Reform your doc for concerns of JS developers</span>
*   <span>Dart version will be taken on by the Dart team</span>

<span></span>

<span></span>

## <span>Contributing and Conventions</span>

<span>The angular.io project uses commit message conventions when it comes to contributions. The conventions are used in the AngularJS and the Angular 2 project. Tools are then used to generate changelogs for the project automatically. The commit message conventions can be found here:</span> <span class="c8">[https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md#commit](https://www.google.com/url?q=https://github.com/angular/angular.js/blob/master/CONTRIBUTING.md%23commit&sa=D&ust=1458568840452000&usg=AFQjCNGmcZM6uvBsEq9Pnccu--JgQGLB4w)</span>

<span></span>

<span>Please use these conventions when shaping commits as contribution to the project.</span>

<span></span>

<span></span>

<span></span>

## <span>Asking Questions</span>

<span>Please ask questions if you get stuck. If we haven’t already done so, ping</span> <span class="c8">[naomib@google.com](mailto:naomib@google.com)</span><span> (or</span> <span class="c8">[iminar@google.com](mailto:iminar@google.com)</span><span> from 08/25-08/30)</span> <span> to get added to the docs-authoring channel on Slack. Use Slack for asking for reviews, quick questions, and other communication with the core team members and writers who are working on the docs.</span>

<span></span>

<div class="c4">

[[a]](#cmnt_ref1)<span class="c9">We need to determine how to do this when it comes time to move to markdown.</span>

</div>

<div class="c4">

[[b]](#cmnt_ref2)<span class="c9">There is a special format for asides among our Jade styles</span>

</div>

<div class="c4">

[[c]](#cmnt_ref3)<span class="c9">Introduce theory at your peril! The Dev Guide is a bad place for theory</span>

</div>

<div class="c4">

[[d]](#cmnt_ref4)<span class="c9">I am leery of talk about why Angular is designed this way. Do that somewhere else. Let's not do that in the Dev Guide.</span>

</div>

<div class="c4">

[[e]](#cmnt_ref5)<span class="c9">Agreed that this should not be in the dev guide.</span>

<span class="c9"></span>

<span class="c9">I think only after we tackle the dev guide should we author a secondary set of docs that are concept-oriented and contain these details.</span>

</div>

<div class="c4">

[[f]](#cmnt_ref6)<span class="c9">The DevGuide driven by problem/example pairs.  Start with them, don't "conclude" with them</span>

</div>

<div class="c4">

[[g]](#cmnt_ref7)<span class="c9">We should include good/bad example sentences.</span>

</div>

<div class="c4">

[[h]](#cmnt_ref8)<span class="c9">I appreciate this advice but it can be worse to speak in absolutes.</span>

<span class="c9"></span>

<span class="c9">I may not know how often a timeout occurs. It may be sufficient to say that it is rare.</span>

<span class="c9"></span>

<span class="c9">I agree that if you equivocate, you should illuminate by making clear what drives the uncertainty.</span>

</div>

<div class="c4">

[[i]](#cmnt_ref9)<span class="c9">Accuracy is most important, followed by clarity. If you can't think of a way to replace a vague qualifier with something more accurate, it's okay to leave it in place.</span>

<span class="c9"></span>

<span class="c9">These guidelines are not absolute.</span>

</div>

<div class="c4">

[[j]](#cmnt_ref10)<span class="c9">From the wonderful "Framework Design Guidelines" by Brad Abrams, now (still?) a Googler</span>

</div>

<div class="c4">

[[k]](#cmnt_ref11)<span class="c9">Need to confirm. We should pick one</span>

</div>

<div class="c4">

[[l]](#cmnt_ref12)<span class="c9">I don't think this belongs here. It's not a content author's concern.</span>

</div>

<div class="c4">

[[m]](#cmnt_ref13)<span class="c9">Need to confirm. We should pick one</span>

</div>