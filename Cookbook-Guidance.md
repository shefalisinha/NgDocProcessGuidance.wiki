<span>Cookbook Guidance</span>

<span>The “Cookbook” documentation series aims to give developers answers to common Angular 2 implementation questions.</span>

<span></span>

<span>We’ll have “cookbook chapters” for different feature areas such as  
</span>

*   <span>ARIA (marcy sutton)</span>
*   <span>Data binding</span>
*   <span>DI</span>
*   <span>Http</span>
*   <span>Http interceptors</span>
*   <span>Observables</span>
*   <span>Component communication</span>
*   <span>Component and directive construction</span>
*   <span>Component Router</span>
*   <span>Setting the document title (Brad email based on</span> <span class="c14">[Ben post](https://www.google.com/url?q=http://www.bennadel.com/blog/3050-setting-the-window-document-title-in-angular-2-beta-9.htm&sa=D&ust=1458410079203000&usg=AFQjCNGL4WVAzfhAGwAoD9NIH39wyOxTZw)</span><span>)</span>

<span></span>

# <span>Cookbook Style</span>

<span>Cookbook chapters consist of recipes in “How to” style with a minimum of explanation and no theory.</span>

<span></span>

<span>Please make reference to the appropriate passage in the DevGuide chapter. If you can’t find an in page link, consider adding one to the chapter.</span>

<span></span>

<span>The voice should</span> <span class="c6">be terse</span><span> (much more terse than DevGuide) but friendly.</span>

*   <span>Cut words … cut, cut, cut.</span>
*   <span>Use short declarative sentences. Imperatives are good: “Use input properties”</span>
*   <span>Avoid passives because they are hard to understand.</span>
*   <span>Try to avoid personal pronouns.</span>
*   <span>If needed, use  “we” and “us” rather than “you”; avoid “he” and “she”.</span>

<span></span>

<span>A good recipe uses a straightforward, self-describing title. The title should be terse. Ideally it describes both the problem and mentions a technical term in the solution.</span>

<span></span>

<span> example:</span>

<span> “Pass information from parent to child using input binding”</span>

<span></span>

<span>Each cookbook has a minimum of 5 recipes (I made that number up). We will grow the cookbook over time but five should be enough to publish a first version.</span>

<span></span>

<span>Put a</span> <span class="c6">Table of Contents (TOC)</span><span> at the top with links to the recipes</span>

<span class="c2"></span>

<span>Add the following anchor at the top of the page … or just above the TOC:</span>

<span class="c2"><a id="top"></a></span><span>.</span>

<span></span>

<span>A [Live Example] link that points to Plunker should at the top of the cookbook, just below the TOC. You may also include a link within a recipe if/when that makes sense.</span>

<span></span>

<span>Add a link to the top  at the bottom of each recipe:</span>

<span class="c2">[back to top](#top)</span>

<span></span>

<span>Precede each recipe with  
</span><span class="c2">.l-main-section</span>

<span></span>

<span></span>

<span></span>

## <span>Example</span>

<span></span>

<span>An event binding recipe might look like this:</span>

<span></span>

<span class="c2">.l-main-section</span>

<span class="c2"><h2</span> <span class="c2 c7">id="bind-button-click"</span><span class="c2">></span>

<span><a id="</span><span class="c2">bind-button-click</span><span>"></a></span>

<span class="c13">##</span> <span class="c13">Bind button click to a component method</span>

<span class="c2"></h2></span>

<span></span>

<span class="c2"><button (click)="deleteHero()">Delete</button></span>

<span></span>

<span>The binding, `</span><span class="c2">(click)=”deleteHero()</span><span>` invokes the component’s `</span><span class="c2">deleteHero</span><span>` method when the user clicks the button.</span>

<span></span>

<span>See</span> <span class="c12">Event Binding</span><span> in the</span> <span class="c14"><a class="c5" href="">Template Syntax</a></span><span> chapter.  

</span><span class="c2">[Back to top](#top)</span>

<span></span>

<span>HTML is  also ok for the header and footer:</span>

<span>  
</span><span class="c2"><h2 id="bind-button-click"></span>

<span> </span> <span class="c2">Bind button click to a component method</span>

<span class="c2"></h2></span>

<span class="c2">...</span>

<span class="c2"><a href="#top">Back to top</a></span>

<span></span>

# <span>Cookbook Chapter Sample</span>

<span>Every cookbook chapter</span> <span class="c6">must</span> <span>be accompanied by a working sample. The sample</span> <span class="c6">must</span> <span>run as a Plunker. It</span> <span class="c6">must</span> <span>(soon) be validated by e2e tests.</span>

<span></span>

<span class="c6">ONE sample per chapter</span><span>. It can (and probably will) have an AppComponent that displays a child component per recipe.</span>

<span></span>

<span>The sample</span> <span class="c6">must conform to our sample coding conventions</span> <span>including:</span>

*   <span>component element names are hyphenated.</span>
*   <span>dash-case for file names</span>
*   <span>use the proper suffixes, eg., `.component.ts`, `.component.html`, `.service`, etc.</span>

<span></span>

<span class="c6">Samples must have a TOC</span><span> with links that parallels the cookbook chapter TOC, including links to the recipes and links back to the TOC.</span>

<span></span>

<span class="c2"><h2 id="bind-button-click"></span>

<span class="c2">  Bind button click to a component method</span>

<span class="c2"></h2></span>

<span class="c2">...</span>

<span class="c2"><a href="#top" class="to-top">top</a></span>

<span></span>

<span>Add this `to-top` class to `</span><span class="c2"><style></span><span>` tag in</span> <span class="c2">index.html</span><span> or to the `</span><span class="c2">styles.css</span><span>` if your sample has one.</span>

<span class="c2">    <style></span>

<span class="c2">      .to-top {margin-top: 8px; display: block;}</span>

<span class="c2">    </style></span>

<span></span>

<span></span>

<span>The sample</span> <span class="c12">does not</span><span> have to make application sense. It exists to validate that the recipes work. It doesn’t tell a story. It doesn’t have to stick to the hero theme. It just has to work.</span>

<span></span>

<span>Pick component names that are easy to correlate with the sample.</span>

<span></span>

<span>Tests must minimize setup</span>

<span>Tests must define variables in the narrowest possible scope.</span>

<span>Tests should be DRY</span>

<span></span>

<span>See the sample for the Template Syntax chapter.</span>

<span></span>

# <span>Cookbook Folder Structure</span>

<span>The infrastructure for cookbook samples is the same as for Dev Guide samples.</span>

<span></span>

<span>Cookbook chapters will be in the</span> <span class="c2 c6">cookbook</span><span> folder that is parallel to the Developer Guide folder.</span>

<span></span>

<span>Folder and contents should follow the same structure (including language tracks) as the Dev Guide chapters.</span>

<span></span>

<span>Cookbook samples go in the</span> <span class="c2 c6">_examples</span><span> folder which has a flat structure.</span>

<span></span>

<span>Please</span> <span class="c6">prefix</span><span> the cookbook sample folders with</span> <span class="c2 c6">cb-</span><span> so that they sort together and don’t collide with chapter samples. Please add an additional prefix to the sample folders to represent the feature are (such as</span> <span class="c2 c6">di</span><span>,</span> <span class="c2 c6">compcomm</span><span>, etc.) so that the samples for the same feature areas are listed adjacently.</span>

<span></span>

<span>Images (they are optional) should be put into t</span><span class="c6">heir own folders</span><span> within the</span> <span class="c2 c6">resources/images/cookbooks</span><span> folder, e.g. resources/images/component-communications/</span>

<span></span>