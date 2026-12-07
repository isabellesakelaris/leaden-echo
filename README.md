# Leaden Echo

## Background
The idea for this project arose for me about seven years ago, while I was writing poems for my undergraduate thesis. As a life-long musician and student of English literature, I held the conviction that poetry and music were sister arts, and I set out to write poems that explored that relationship as I saw it. I studied William Carlos Williams’ American measure, which was Williams’ attempt to write a poetic meter (for lack of a better term) that approximated the natural rhythms of American speech. He did so in a reaction to “the rigidity of the poetic foot,” which he believed was limiting [(Williams)](https://www.poetryfoundation.org/articles/69393/the-poem-as-a-field-of-action).
<br><br>
Ironically, the predecessor to Williams’ project was Victorian poet Gerard Manley Hopkins’ **sprung rhythm**, which was intended to "reflect the dynamic quality and variations of common speech, in contrast to the monotony of iambic pentameter,” that was popular at the time [(Sprung rhythm)](https://www.poetryfoundation.org/education/glossary/sprung-rhythm). Sprung rhythm appealed to me, as I had grown up singing in an Anglican church choir that frequently performed Victorian-era music. The meter consists of one- to four-syllable **feet**, or metrical units, beginning with a stressed syllable (Sprung Rhythm). The **spondee**, or two consecutive stressed syllables, appears frequently in Hopkins’s poems that are believed to be written in sprung rhythm. 
<br><br>
As I learned more about the American measure, sprung rhythm, and accentual-syllabic verse, I practiced a great amount of **scansion**, or the graphical tracking of a poem’s meter through the annotation of stressed and unstressed syllables. Scansion appealed to me because it created an artifact akin to a musical score, and I developed the belief that a poet’s use of punctuation and white space impacted how a given poem might be scanned. As I turned the idea over in my mind, I always thought Hopkins’ poems would be a good candidate for an analysis to prove my theory. But scanning poems is time-consuming, and I had a thesis to write, after all. 
<br><br>
Almost a decade later, I am pleased to return to the idea—and to Hopkins’ poetry—equipped with knowledge of Python and aided by [Prosodic](https://github.com/quadrismegistus/prosodic), a program created to conduct scansion and other types of poetic analysis. Using Prosodic, my goal was to scan Hopkins’ poetry at scale, and then to compare the computed scans with my own hand-scanned versions, to see if I could glean any insights into the poet’s body of work overall and on the line level. My hypothesis was that, while code would be able to draw out interesting findings from the poet’s body of work, it would be difficult to scan individual poems well. I believe scansion is more of an art than a science, and I maintain the belief that components of a line that may be incomprehensible to a computer program, such as connotation and vocal inflection, are key to the process.
<br><br>
## Methodology
I used [*The Project Gutenberg eBook of Poems of Gerard Manley Hopkins*](https://www.gutenberg.org/cache/epub/22403/pg22403-images.html) as my primary source. I chose it because of the ease-of-access, but more importantly, because it was edited by Hopkins’ friend Robert Bridges, so I trust it as an authentic source for Hopkins’ vision.
<br><br>
I downloaded the ebook as a plain-text file and cleaned the data using Python and Pandas. This involved editing out the front-matter, editor’s note, and other valuable-but-unnecessary contents. I noticed a pattern in the file, that poem titles were bookended by underscores (_) and began with a number, so I wrote code using regular expressions to locate the titles and separate them from the poem text itself. I also recorded the number of the poem using regular expressions. The regular expressions were the most challenging to write, and I frequently turned to the [re documentation](https://docs.python.org/3/library/re.html), as well as StackOverflow forums for guidance. When I did so, I noted the source of the solution in a comment in [my Jupyter notebook](https://github.com/isabellesakelaris/leaden-echo/blob/main/notebook/working_file.ipynb)). Once I had the poem numbers, titles, and text, I wrote additional data cleaning commands to strip out stanza breaks and other blank values from the poetic texts, and I created a dataframe to more easily navigate the dataset.
<br><br>
After I had collected and cleaned the data, I used Prosodic’s parse function to compute the “best” scan of each line of every poem. The creators of Prosodic go into great detail on their methodology in the Prosodic documentation, explaining how it uses the Carnegie Mellon pronounciation dictionary, as well as mathematical models to compute the “best” (or, most probabilistic) parse of a line [(Ryan Heuser, Josh Falk, Arto Anttila, & Sam Bowman)](https://github.com/quadrismegistus/prosodic).
<br><br>
From there, I used Pandas to analyze patterns in the “best” parses for each poem, noting the average syllables in a foot, as well as the most common foot type and the line count in each poem. I also computed the percentage of lines with irregular foot types, including the spondee (stressed-stressed), bacchius (unstressed-stressed-stressed), and antibacchius (stressed-stressed-unstressed). I included the bacchius and antibacchius because I noticed in the Prosodic documentation that the program does not use feet, but line-parts, which are derived from phonemes. For that reason, I figured that what Prosodic claimed was a “foot” would be variable, and since I was looking for two stressed syllables in a row, which might hint at a poem written in sprung rhythm, I thought including three-syllable feet in addition to the more common di-syllabic foot made sense.
<br><br>
## Findings
For the most part, my findings validated my hypothesis: that programming is useful to analyze a poet’s body of work, but that manual close reading and scansion may be more effective for the analysis of a single poem. 
<br><br>
Prosodic shows that Hopkins frequently wrote in pentameter, or a ten-syllable line with five feet per line. The shortest line in Hopkins’ body of work was one foot, or two syllables (likely “Praise him,” from “Pied Beauty”—more on that in a moment). The longest line in Hopkins’ body of work was nine feet, or 18 syllables. However, it is worth noting that after 18 syllables, Prosodic reverts to line-part analysis, so it could be that 18 is the maximum number of syllables Prosodic will record.
<br><br>
This scatter plot shows the number of feet per line and lines per poem in Hopkins' work.
<img src="assets/feet_line_count.png" alt="a scatter plot showing the number of feet and number of lines per poem" width="600">
<br><br>
In addition to the count of feet per line and lines per poem, I also looked into foot type. The most common foot type in Hopkins’ poetry, according to Prosodic, was the iamb (unstressed-stressed), followed by the trochee (stressed-unstressed). It follows that Prosodic found most Hopkins poems were written in iambic pentameter (ten-syllable lines with iambs as the dominant foot type). However, 92% of Hopkins’ poems included at least one irregular foot, where irregular is defined as containing a spondee, bacchius, or antibacchius. 
<br><br>
This graph shows Hopkins' use of irregular rhythm per poem.
<img src="assets/irregular_poems.png" alt="a pie chart showing that 92% of poems had an irregular lines" width="600">
<br><br>
The data as interpreted by Prosodic suggests that Gerard Manley Hopkins used irregular feet in most poems, which is consistent with the idea that he used irregular rhythms for artistic purposes. For example, a break with rhythmic convention like using a spondee on "Praise him," (which is a full line where every syllable is stressed) at the end of "Pied Beauty". In this case, Hopkins uses the spondee for emphasis, both to praise God and to urge the reader to do the same. Hopkins' irregular lines make up approximately 12% of all lines in the dataset.
<br><br>
This graph shows Hopkins' use of irregular rhythm per line, subdivided by foot type.
<img src="assets/irregular_lines.png" alt="a pie chart showgin that 12% of lines had an irregular rhythm" width="600">
<br><br>
Scanning a poem by hand makes it clear that Prosodic may underestimate the number of irregular feet in a line—perhaps by design; with an admittedly cloudy understanding of the math behind the program, I hypothesize that the “best” parse of a line may be biased toward the most *normal* parse of the line. What follows is Prosodic’s “best” scan of Hopkins’ “Pied Beauty,” which is widely believed to be written using sprung rhythm, compared to my own manual scan. Where my opinion diverges from the program’s, I’ve highlighted the text in blue. Syllables in capital letters mark a stressed syllable. Note that Prosodic’s version is stripped of white space and punctuation, which greatly influenced my own scan of the poem.
<br><br>
Prosodic's version of the scan
<br>
<img src="assets/prosodic_version.png" alt="Prosodic's version of the scan" width="600">
<br><br>
My scan
<br>
<img src="assets/my_version.png" alt="My version of the scan" width="600">
<br><br>
Below, you will also find a reading of the poem. I encourage you to listen to it as you read the different scans to see how they align or diverge from the spoken performance.
<br><br>
<audio controls>
  <source src="assets/pied_beauty.m4a" type="audio/mp4">
  Your browser does not support the audio element.
</audio>
<br><br>
I found using code to analyze poetry a worthwhile exercise, and an interesting one. I feel I have a better understanding of the shape, if you will, of Hopkins’ poems—largely consistent in length and foot-type, often employing irregular rhythms for expressive effect. I also feel I have a renewed appreciation for the practices of close reading and scansion, which are difficult (if not impossible) to replicate with machines. That said, my understanding of scansion was certainly enriched by the comparison of the mathematically sound scan of a Hopkins poem against my own.
