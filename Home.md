# Bacteriophage ORF detection and prediction using Machine Learning Methods

## Index
* [Background](https://github.com/michelle-an/BDA696/wiki/Home/#first-some-background-so-what-are-bacteriophages-anyways)
* [Goals](https://github.com/michelle-an/BDA696/wiki/Home/#goals-for-this-project)
* [User Guide](https://github.com/michelle-an/BDA696/wiki/Home/#how-to-use-this-tool)
* [Feature Creation](https://github.com/michelle-an/BDA696/wiki/Home#how-to-generate-features-for-the-model)
* [Feature Analysis](https://github.com/michelle-an/BDA696/wiki/Home/#so-which-features-are-best)
* [Trimming Features](https://github.com/michelle-an/BDA696/wiki/Home/#getting-rid-of-bad-features)
* [Training](https://github.com/michelle-an/BDA696/wiki/Home#time-to-teach-some-machines)


### First, some background. So what are bacteriophages anyways?

![bacteriophage infecting a bacteria cell](https://upload.wikimedia.org/wikipedia/commons/0/03/Phage_injecting_its_genome_into_bacterial_cell.png)

[Bacteriophages](https://en.wikipedia.org/wiki/Bacteriophage), also simply called phages, are viruses that infect bacteria, but are harmless to us.

With a total estimate of 10^31 particles, bacteriophages are the most abundant biological entities on Earth.

After infecting a bacteria cell a phage can enter a state called [lysogeny](https://en.wikipedia.org/wiki/Lysogenic_cycle), where the phage DNA is incorporated into the host cell chromosomes. While an infection can result in the bacterial cell dying, sometimes it doesn't. This cell can then go on to make copies of itself, each containing parts or all of the phage DNA.

When researchers sequence the genomes of bacteria, sometimes they find genes that actually belong to phages. Pretty cool! But what happens if a researcher finds a piece of DNA that looks like a gene, but no one has categorized its function yet. How does the researcher know whether this is potential uncharacterized gene is a bacterial gene or a phage gene? Of course, the researcher could look for similar genes and see if any of them are from phages. But phage genes can mutate so quickly and sometimes only part of the gene is left in the bacterial chromosome, so this doesn't always help.

This is where ML comes in handy. Classifiers can read in a DNA sequence and make predictions about which classification that gene belongs to. 

[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Home/#index)
***

### Goals for this project.

Bacteriophage structural genes can be roughly split into 11 classifications. Classifying a gene into each of these 11 classes is the eventual goal, but for now I want to try and predict if a gene that we know comes from a bacteriophage is a _portal_ or _not-portal_. 

[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Home/#index)

***

### How to use this tool

First, download all files in the _Final_Assignment_ folder on this github page to your working directory. Next, if you do not have it already, download Docker. Add whatever sequences you are interested in classifying in the user_inputs directory in [.fasta format](https://en.wikipedia.org/wiki/FASTA) (one sequence per file please). Then in a command prompt or terminal window navigate to your working directory and run `docker-compose up`. Give the model some time to train and eventually the predictions will be saved into a new folder called _results_. It takes a little under two hours to run this on my 2019 MacBook Pro, so be patient.

Additionally the script will generate all the feature inspection graphs you can find in this wiki for each of the features and an html file that can assist you in browsing through them. Also a pickled random forrest classifier is saved that can be loaded into a python script on your computer if you want to play around with an already trained and fitted version of the model. Keep in mind, to do this you'll need to copy the code from `predict.py` to generate the necessary features as an array. Lastly, the .csv files with all training data is included in the output.

Before running the container a second time, make sure to move all files you wish to keep in the _results_ folder to another folder on your computer. Then delete the folder from your computer and run <sh cleanup.sh> to remove all old docker containers and images from your system. _(note: This script will delete all containers and images!! If you use docker for other projects, delete each container one by one manually)._


[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Home/#index)

***


### How to generate features for the model?

Each protein is made up of 21 amino acids in a specific order. Trying just the frequency of each amino acid as its own feature turned out to be a predictably bad idea. Fortunately the [`biopython`](https://biopython.org/) package [`SeqUtils`](https://biopython.org/docs/1.75/api/Bio.SeqUtils.ProtParam.html) came to the rescue. Biopython is a set of useful tools for biological researchers to analyze DNA and protein sequences using python, and works as a good starting point to generate some of the first features that can be used.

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

These are some of the useful features from biopython. Unfortunately, biopython only generated 10 useful features. A model with that few features isn't always terrible, but this could use some more options to choose from. Luckily, some creativity can expand this list and even retain some positional information from the original sequence. Splitting each sequence into quintiles and running these features on each quintile helps expand the list of features. Each quintile retains some positional information as well. Knowing how some of these features are calculated, it doesn't make sense to run all of them on the quintiles. Still, this helps grow the number of features quite a bit. 

`Biopython.SeqUtils` can also estimate the flexibility score of each 7 amino acid oligomer in the sequence. This presents a few opportunities for additional features. Because each output is a list of values of varying lengths, there are a lot of opportunities for unique ways to compress the output into a single variable. Obviously a mean can be calculated, as well as quintile means, but the data can be smoothed to remove any large sudden peaks in flexibility to analyze magnitude and relative positions of the most flexible regions. Also flexibility can be measured at only the very beginning and end of the data in a way that would have produced less accurate or less meaningful results for some of the other biopython modules. 

 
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


[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Home/#index)


***

### So which features are best

Features were analyzed first by graphing _portal_ and _not-portal_ separately. Below are some examples of these plots for continuous features and boolean categorical features.

![violin plot](https://i.ibb.co/6R2xxWS/Screen-Shot-2020-12-17-at-6-16-28-PM.png) 

![heatplot](https://i.ibb.co/VxfW0xN/newplot-18.png)

Next, each feature's t-value was calculated using [statsmodels logit](https://www.statsmodels.org/stable/generated/statsmodels.formula.api.logit.html). The graph below shows the absolute values of each feature's t-value sorted small to large. Better values are on the right. P-values were calculated but not shown, as the p-values for a dataset of this size tend to be so small that they are almost meaningless.

![t values](https://i.ibb.co/Tk5fW8D/t-val-better.png)

Additionally, correlation ratios were determined using [Cramer's V goodness of fit estimator](https://en.wikipedia.org/wiki/Cram%C3%A9r%27s_V). For each feature, a score was calculated determining the strength of the correlation between the feature's values and the _classification_ column of the dataset. This gives us a different method then a t-test to check correlation that can help us identify patterns of high quality variables.

![correlation ratios](https://i.ibb.co/V945jRZ/corr.png)

A third method used was the [sklearn](https://scikit-learn.org/stable/modules/classes.html) [Random Forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) [feature_importances_](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html#sklearn.ensemble.RandomForestClassifier.feature_importances_) property. This calculates the Gini importance of each feature using a random forest classifier. Higher numbers indicate a more important feature. This method isn't perfect, but each additional method gives a unique perspective on the data to help determine which features are worth keeping.

![feature importance](https://i.ibb.co/p2B14kb/RF-imp.png)

Lastly, the weighted mean squared difference (wMSD) was calculated for each feature using 10 bins. Each feature was sorted and divided into 10 bins with equal ranges. The mean response of the values in each bin was calculated and compared to the mean response of the population as a whole by calculating `(bin mean - population mean)**2`. Lastly, the wMSD values of each bin were adjusted proportionally to the sample size of each bin and summed to give a single value for the feature as a whole. The first histogram below shows the total wMSD for each feature. The second plot shows how a single plots features can be graphed to look for trends as the value increases in the feature. Consistent trends from low to high bins can help find clear correlations between the feature and the response. 

![wMSD single graph](https://i.ibb.co/ZThfqRt/Screen-Shot-2020-12-17-at-6-40-56-PM.png)

![wMSD](https://i.ibb.co/tPGLYDS/Screen-Shot-2020-12-17-at-6-44-52-PM.png)


[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Home/#index)

***

### Getting rid of bad features

Models do well with better features. That doesn't mean models do well with more features. If the model is fed garbage features, then you'll end up with garbage results. Now that the features have been analyzed and broken down, it's time to look at which can be removed and which should stay.  


<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky" colspan="4">Remaining Features</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">Isoelectric point</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">basic fraction q1</span></td>
    <td class="tg-0lax">molecular weight</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">acidic fraction q1</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">Isoelectric point q1</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">basic fraction q2</span></td>
    <td class="tg-0lax">peak flexibility smoothed</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">acidic fraction q4</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">Isoelectric point q5</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">basic fraction q3</span></td>
    <td class="tg-0lax">peak flexibility position</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">acidic fraction q5</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">instability index</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">basic fraction q4</span></td>
    <td class="tg-0lax">mean flexibility at end</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">gravy score</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">aromaticity index<br></td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">basic fraction q5</span></td>
    <td class="tg-0lax">Leu-Leu dimer frequency</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">gravy score q5</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">acidic fraction</td>
    <td class="tg-0lax">molar extinction <br>coefficient 1</td>
    <td class="tg-0lax">Sheet secondary fraction</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">acidic isoelectric point</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">basic fraction</td>
    <td class="tg-0lax">molar extinction <br>coefficient 2</td>
    <td class="tg-0lax">isoelectric point * (acidic <br>fraction + bacic fraction)</td>
    <td class="tg-0lax"><span style="font-weight:400;font-style:normal">more acidic</span></td>
  </tr>
</tbody>
</table>

Obviously some features preformed better than others in the analysis above. No single limit was set to exclude features. Instead, features were assessed holistically across all the above charts to determine if they preformed well in any single scoring method or performed decently across multiple methods. Surprisingly, some of the quintiles consistently preformed better than other quintiles of the same feature. Isoelectric point looks like a pretty good feature in the graphs above. But only the 1st and 5th quintiles scored consistently well. The middle quintiles seemed to be far less predictive of the response. Acidic fraction similarly didn't do as well in quintiles 2 and 3 as it did in quintiles 1, 4, and 5. Additionally, gravy score seemed most important at quintile 5.

Mean flexibilities overall did pretty poorly and were thrown out. Only the smoothed peak flexibility, flexibility at ends, and peak flexibility position were worth saving. It looks like mean flexibility across larger regions isn't as important as identifying information about highly flexible areas. The short and long repeats also didn't do well enough to justify including.

Next, each feature was plotted against each other feature using the MSD method from above. This produced more than 600 [3-D surface plots](https://plotly.com/python/3d-surface-plots/) which can be used to find correlations between features. The goal was to identify features that seemed highly correlated that could somehow be combined and reduced into a single feature. However, none of the retained features stood out as particularly well correlated. Even the same calculation across different quintiles produced different outputs. The plots are available in the results folder, but no further reduction in features was done using these plots.

At this point the dataset was left with 26 continuous and 2 categorical features.

[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Home/#index)


***

### Time to teach some machines!
![machine learning](https://media.istockphoto.com/vectors/the-robot-astronaut-man-sits-with-laptop-search-on-the-internet-vector-id946835108?k=6&m=946835108&s=612x612&w=0&h=3hT73mfaZnwgt6hFt7R4hGLdvQbOoiQImVcap14z9bI=)


Data was split using the [sklearn.model_selection train_test_split module](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html) with 20% of the data reserved for testing. Next, three different classifiers ([Random Forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html), [K-Nearest Neighbors](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html), and [Support Vector Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html)) were fitted to the same training data and tested with the same test data to determine which model preformed best. The random forest and KNN models were scaled using the [sklearn Normalizer()](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.Normalizer.html) function and the SVC model using [StandardScaler()](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html). 

The [positive and negative predictive values](https://en.wikipedia.org/wiki/Positive_and_negative_predictive_values) and accuracy scores are shown below for each model. Random Forest and SVC both did well, while KNN seems to have had a bit more trouble with this dataset. The >95% accuracy scores are surprisingly good considering the difficulty other published models have in classifying phage genes. This makes sense though when considering that all the sequences provided were preselected for known phage genes, and all that is being predicted is whether or not the gene codes for a portal protein. This result would likely be much lower if bacterial genes were also fed into the model. SVC took longer to train than the other two models combined, but I decided to use it over Random Forest due to the slight increase in negative predictive value and accuracy.


![Classifier Performance ](https://i.ibb.co/VwPsXKD/newplot-13.png)

After running a prediction on a user input, the model saves a .txt file containing the name of the file, the sequence provided and the values for each calculated feature. The prediction is shown at the top of the file. Below is an example of an output from one of the pre-provided sample .fasta input files.

![sample output](https://i.ibb.co/0ry591M/Screen-Shot-2020-12-19-at-3-09-20-PM.png)

[_Back to Index_](https://github.com/michelle-an/BDA696/wiki/Home/#index)


***


> All plots were generated with [plotly](https://plotly.com/python/).

> Note: Don't want to spend time retraining the model each time? Save the .plk output file and remove the `RUN python import_graph_train_test.py` line from the Dockerfile. 




