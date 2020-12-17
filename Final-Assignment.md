# Bacteriophage ORF detection and prediction using Machine Learning Methods

## Index
* [Background](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#first-some-background-so-what-are-bacteriophages-anyways)
* [Goals](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#goals-for-this-project)
* [User Guide](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#how-to-use-this-tool)
* [Feature Selection](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#how-to-choose-the-best-features-for-the-model)







### First, some background. So what are bacteriophages anyways?

[Bacteriophages](https://en.wikipedia.org/wiki/Bacteriophage), also simply called phages, are viruses that infect bacteria, but are harmless to us.

With a total estimate of 10^31 particles, bacteriophages are the most abundant biological entities on Earth.

After infecting a bacteria cell a phage can enter a state called [lysogeny](https://en.wikipedia.org/wiki/Lysogenic_cycle), where the phage DNA is incorporated into the host cell chromosomes. While an infection can result in the bacterial cell dying, sometimes it doesn't. This cell can then go on to make copies of itself, each containing parts or all of the phage DNA.

When researchers sequence the genomes of bacteria, sometimes they find genes that actually belong to phages. Pretty cool! But what happens if a researcher finds a piece of DNA that looks like a gene, but no one has categorized its function yet. How does the researcher know whether this is potential uncharacterized gene is a bacterial gene or a phage gene? Of course, the researcher could look for similar genes and see if any of them are from phages. But phage genes can mutate so quickly and sometimes only part of the gene is left in the bacterial chromosome, so this doesn't always help.

This is where ML comes in handy. Classifiers can read in a DNA sequence and make predictions about which classification that gene belongs to. 

***

### Goals for this project.

Bacteriophage structural genes can be roughly split into 11 classifications. Classifying a gene into each of these 11 classes is the eventual goal, but for now I want to try and predict if a bacteriophage gene is a _portal_ or _not-portal_. 

***

### How to use this tool

First, download all files in the ************* folder on this github page to your working directory. Next, if you do not have it already, download Docker. Add whatever sequences you are interested in classifying in the user_inputs directory in [.fasta format](https://en.wikipedia.org/wiki/FASTA) (one sequence per file please). Then in a command prompt or terminal window navigate to your working directory and run `docker-compose up`. Give the model some time to train and eventually the predictions will be saved into a new folder called ******** .

Additionally the script will generate all the feature inspection graphs you can find in this wiki for each of the features, as well as a pickled random forrest classifier that can be loaded into a python script on your computer if you want to play around with an already trained and fitted version of the model. Keep in mind, you'll need to copy the code from `predict.py` to generate the necessary features as an array. Also the .csv file with all training data is included in the output.


***


### How to choose the best features for the model?

Each protein is made up of 21 amino acids in a specific order. 




# Bacteriophage ORF detection and prediction using Machine Learning Methods

## Index
* [Background](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#first-some-background-so-what-are-bacteriophages-anyways)
* [Goals](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#goals-for-this-project)
* [User Guide](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#how-to-use-this-tool)
* [Feature Selection](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#how-to-choose-the-best-features-for-the-model)







### First, some background. So what are bacteriophages anyways?

[Bacteriophages](https://en.wikipedia.org/wiki/Bacteriophage), also simply called phages, are viruses that infect bacteria, but are harmless to us.

With a total estimate of 10^31 particles, bacteriophages are the most abundant biological entities on Earth.

After infecting a bacteria cell a phage can enter a state called [lysogeny](https://en.wikipedia.org/wiki/Lysogenic_cycle), where the phage DNA is incorporated into the host cell chromosomes. While an infection can result in the bacterial cell dying, sometimes it doesn't. This cell can then go on to make copies of itself, each containing parts or all of the phage DNA.

When researchers sequence the genomes of bacteria, sometimes they find genes that actually belong to phages. Pretty cool! But what happens if a researcher finds a piece of DNA that looks like a gene, but no one has categorized its function yet. How does the researcher know whether this is potential uncharacterized gene is a bacterial gene or a phage gene? Of course, the researcher could look for similar genes and see if any of them are from phages. But phage genes can mutate so quickly and sometimes only part of the gene is left in the bacterial chromosome, so this doesn't always help.

This is where ML comes in handy. Classifiers can read in a DNA sequence and make predictions about which classification that gene belongs to. 

***

### Goals for this project.

Bacteriophage structural genes can be roughly split into 11 classifications. Classifying a gene into each of these 11 classes is the eventual goal, but for now I want to try and predict if a bacteriophage gene is a _portal_ or _not-portal_. 

***

### How to use this tool

First, download all files in the ************* folder on this github page to your working directory. Next, if you do not have it already, download Docker. Add whatever sequences you are interested in classifying in the user_inputs directory in [.fasta format](https://en.wikipedia.org/wiki/FASTA) (one sequence per file please). Then in a command prompt or terminal window navigate to your working directory and run `docker-compose up`. Give the model some time to train and eventually the predictions will be saved into a new folder called ******** .

Additionally the script will generate all the feature inspection graphs you can find in this wiki for each of the features, as well as a pickled random forrest classifier that can be loaded into a python script on your computer if you want to play around with an already trained and fitted version of the model. Keep in mind, you'll need to copy the code from `predict.py` to generate the necessary features as an array. Also the .csv file with all training data is included in the output.


***


### How to choose the best features for the model?

Each protein is made up of 21 amino acids in a specific order. 





# Bacteriophage ORF detection and prediction using Machine Learning Methods

## Index
* [Background](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#first-some-background-so-what-are-bacteriophages-anyways)
* [Goals](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#goals-for-this-project)
* [User Guide](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#how-to-use-this-tool)
* [Feature Selection](https://github.com/michelle-an/BDA696/wiki/Final-Assignment/_edit#how-to-choose-the-best-features-for-the-model)







### First, some background. So what are bacteriophages anyways?

[Bacteriophages](https://en.wikipedia.org/wiki/Bacteriophage), also simply called phages, are viruses that infect bacteria, but are harmless to us.

With a total estimate of 10^31 particles, bacteriophages are the most abundant biological entities on Earth.

After infecting a bacteria cell a phage can enter a state called [lysogeny](https://en.wikipedia.org/wiki/Lysogenic_cycle), where the phage DNA is incorporated into the host cell chromosomes. While an infection can result in the bacterial cell dying, sometimes it doesn't. This cell can then go on to make copies of itself, each containing parts or all of the phage DNA.

When researchers sequence the genomes of bacteria, sometimes they find genes that actually belong to phages. Pretty cool! But what happens if a researcher finds a piece of DNA that looks like a gene, but no one has categorized its function yet. How does the researcher know whether this is potential uncharacterized gene is a bacterial gene or a phage gene? Of course, the researcher could look for similar genes and see if any of them are from phages. But phage genes can mutate so quickly and sometimes only part of the gene is left in the bacterial chromosome, so this doesn't always help.

This is where ML comes in handy. Classifiers can read in a DNA sequence and make predictions about which classification that gene belongs to. 

***

### Goals for this project.

Bacteriophage structural genes can be roughly split into 11 classifications. Classifying a gene into each of these 11 classes is the eventual goal, but for now I want to try and predict if a bacteriophage gene is a _portal_ or _not-portal_. 

***

### How to use this tool

First, download all files in the ************* folder on this github page to your working directory. Next, if you do not have it already, download Docker. Add whatever sequences you are interested in classifying in the user_inputs directory in [.fasta format](https://en.wikipedia.org/wiki/FASTA) (one sequence per file please). Then in a command prompt or terminal window navigate to your working directory and run `docker-compose up`. Give the model some time to train and eventually the predictions will be saved into a new folder called ******** .

Additionally the script will generate all the feature inspection graphs you can find in this wiki for each of the features, as well as a pickled random forrest classifier that can be loaded into a python script on your computer if you want to play around with an already trained and fitted version of the model. Keep in mind, you'll need to copy the code from `predict.py` to generate the necessary features as an array. Also the .csv file with all training data is included in the output.


***


### How to choose the best features for the model?

Each protein is made up of 21 amino acids in a specific order. 




<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-0lax{text-align:left;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-0lax">hi</th>
    <th class="tg-0lax"></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax">bye</td>
  </tr>
</tbody>
</table>