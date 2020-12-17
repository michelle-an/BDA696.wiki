# Bacteriophage ORF detection and prediction using Machine Learning Methods

## Index
* [Background](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/#first-some-background-so-what-are-bacteriophages-anyways)
* [Goals](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/#goals-for-this-project)
* [User Guide](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/#how-to-use-this-tool)
* [Feature Creation](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/#how-to-generate-the-best-features-for-the-model)
* [Feature Analysis](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/#assessing-feature-performance)
* Trimming Features


### First, some background. So what are bacteriophages anyways?

[Bacteriophages](https://en.wikipedia.org/wiki/Bacteriophage), also simply called phages, are viruses that infect bacteria, but are harmless to us.

With a total estimate of 10^31 particles, bacteriophages are the most abundant biological entities on Earth.

After infecting a bacteria cell a phage can enter a state called [lysogeny](https://en.wikipedia.org/wiki/Lysogenic_cycle), where the phage DNA is incorporated into the host cell chromosomes. While an infection can result in the bacterial cell dying, sometimes it doesn't. This cell can then go on to make copies of itself, each containing parts or all of the phage DNA.

When researchers sequence the genomes of bacteria, sometimes they find genes that actually belong to phages. Pretty cool! But what happens if a researcher finds a piece of DNA that looks like a gene, but no one has categorized its function yet. How does the researcher know whether this is potential uncharacterized gene is a bacterial gene or a phage gene? Of course, the researcher could look for similar genes and see if any of them are from phages. But phage genes can mutate so quickly and sometimes only part of the gene is left in the bacterial chromosome, so this doesn't always help.

This is where ML comes in handy. Classifiers can read in a DNA sequence and make predictions about which classification that gene belongs to. 

[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Final-Assignment#index)
***

### Goals for this project.

Bacteriophage structural genes can be roughly split into 11 classifications. Classifying a gene into each of these 11 classes is the eventual goal, but for now I want to try and predict if a bacteriophage gene is a _portal_ or _not-portal_. 

[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Final-Assignment#index)

***

### How to use this tool

First, download all files in the ************* folder on this github page to your working directory. Next, if you do not have it already, download Docker. Add whatever sequences you are interested in classifying in the user_inputs directory in [.fasta format](https://en.wikipedia.org/wiki/FASTA) (one sequence per file please). Then in a command prompt or terminal window navigate to your working directory and run `docker-compose up`. Give the model some time to train and eventually the predictions will be saved into a new folder called ******** .

Additionally the script will generate all the feature inspection graphs you can find in this wiki for each of the features, as well as a pickled random forrest classifier that can be loaded into a python script on your computer if you want to play around with an already trained and fitted version of the model. Keep in mind, you'll need to copy the code from `predict.py` to generate the necessary features as an array. Also the .csv file with all training data is included in the output.


[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Final-Assignment#index)

***


### How to generate features for the model?

Each protein is made up of 21 amino acids in a specific order. Trying just the frequency of each amino acid as its own feature turned out to be a predictably bad idea. Fortunately the [`biopython`](https://biopython.org/) package [`SeqUtils`](https://biopython.org/docs/1.75/api/Bio.SeqUtils.ProtParam.html) came to the rescue. 

<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">Features</th>
    <th class="tg-0lax">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">Molecular Weight</td>
    <td class="tg-0lax">Sum of the Molecular Weight (g/mol) of all Amino Acids </td>
  </tr>
  <tr>
    <td class="tg-0lax">Aromaticity</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Calculate the aromaticity according to Lobry, 1994</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">Instability Index</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Calculate the instability index according to Guruprasad et al, 1990</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">Isoelectric Point</td>
    <td class="tg-0lax">Calculate the pH at which the protein has zero net charge</td>
  </tr>
  <tr>
    <td class="tg-0lax">Helix Fraction</td>
    <td class="tg-0lax">Calculate the fraction of amino acids that are V, I, Y, F, W, or L</td>
  </tr>
  <tr>
    <td class="tg-0lax">Turn Fraction</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Calculate the fraction of amino acids that are </span>N, P, G, or S. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Sheet Fraction</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Calculate the fraction of amino acids that are E, M, A, or L</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">Molar Extinction Coefficient (oxidized)</td>
    <td class="tg-0lax">Calculates the molar extinction coefficient assuming cystines are oxidized.</td>
  </tr>
  <tr>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Molar Extinction Coefficient (reduced)</span></td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Calculates the molar extinction coefficient assuming cystines are reduced.</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">Gravy Score</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">Calculate the gravy according to Kyte and Doolittle, 1982.</span></td>
  </tr>
</tbody>
</table>

These are some of the useful features from biopython that can be used. However, there are some drawbacks here. First, there are only 10 features. A model with that few features isn't always terrible, but this could use some more options to choose from. Luckily, some creativity can expand this list and even retain some positional information from the original sequence. Splitting each sequence into quintiles and running these features on each quintile helps grow the list of features. Each quintile retains some positional information as well.

`Biopython.SeqUtils` can also estimate the flexibility score of each 7 amino acid oligomer in the sequence. This presents a few opportunities for additional features.
 
<table class="tg">
<thead>
  <tr>
    <th class="tg-0lax">Features</th>
    <th class="tg-0lax">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">Mean Flexibility</td>
    <td class="tg-0lax">Take the mean of each of the flexibility scores from the sequence.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Mean Flexibility Quintiles</td>
    <td class="tg-0lax">Same as above, but for each quintile.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Flexibility Ratio Above</td>
    <td class="tg-0lax">The fraction of flexibility scores above specific thresholds<br>(1.01, 1.02, and 1.03)</td>
  </tr>
  <tr>
    <td class="tg-0lax">Flexibility Ratio Below</td>
    <td class="tg-0lax">The fraction of flexibility scores below specific thresholds<br>(0.99, 0.98, 0.97)</td>
  </tr>
  <tr>
    <td class="tg-0lax">Mean Flexibility at Ends</td>
    <td class="tg-0lax">The mean of the flexibility scores at each end of the protein. Ends<br>are defined as the first and last 5% of the sequence.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Peak Flexibility Smoothed</td>
    <td class="tg-0lax">Max flexibility value across the sequence after smoothing by<br>averaging each value with it's 4 nearest neghibors.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Peak Flexibility Relative Position</td>
    <td class="tg-0lax">The relative position on the sequence where the peak flexibility<br>value occurs. </td>
  </tr>
</tbody>
</table>

Next some simple boolean features were generated using data that had already been calculated.

<table class="tg">
<thead>
  <tr>
    <th class="tg-0lax">Features</th>
    <th class="tg-0lax">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">More Acidic</td>
    <td class="tg-0lax">True if Acidic Fraction &gt; Basic Fraction</td>
  </tr>
  <tr>
    <td class="tg-0lax">Short Repeat</td>
    <td class="tg-0lax">True if the sequence contains any sequence of 4 amino acids that repeats<br>elsewhere on the sequence.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Long Repeat</td>
    <td class="tg-0lax">Same as short repeat, but 8 amino acids.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Acidic Isoelectric Point</td>
    <td class="tg-0lax">True if Isoelectric Point &lt; 7</td>
  </tr>
  <tr>
    <td class="tg-0lax">Highly Flexible</td>
    <td class="tg-0lax">True if Mean Flexibility &gt; 1.0</td>
  </tr>
</tbody>
</table>

The end result was 56 features, 51 continuous and 5 boolean, that I could then start analyzing. 


[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Final-Assignment#index)


***

### Assessing feature performance



