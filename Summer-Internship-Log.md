Welcome to Shelby Nelson's summer-internship notebook log.

Each day, I will add to this notebook with my thoughts and notes throughout my internship experience. 

## Table of Contents
**Week 1:**  [05.28.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#280519), [05.30.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#053019)

**Week 2:**  [06.04.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#060419), [06.05.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#060519)

**Week 3:**  [06.18.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#061819), [06.19.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#061919)

**Week 4:**  [06.25.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#062519), [06.26.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#062619)

**Week 5:**  [07.02.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#070219), [07.03.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#070319)

**Week 6:**  [07.09.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#070919), [07.10.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#071019)

**Week 7:**  [07.16.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#071619), [07.17.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#071719)

**Week 8:**  [07.23.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#072319), [07.24.19](https://github.com/shelbynelson/summer-internship/wiki/Summer-Internship-Log#072419)

### **05.28.19**

I initially created this repository, [summer-internship](https://github.com/shelbynelson/summer-internship), as well as downloaded Anaconda to my computer. Next, I started this github wiki to document my progress through the summer.

Alise gave me two links to familiarize myself with XML parsing: <https://www.w3schools.com/xml/> and <https://www.datacamp.com/community/tutorials/python-xml-elementtree>

I am having a little trouble understanding why someone would use attributes rather than just elements, but in the first link's [attribute section](https://www.w3schools.com/xml/xml_attributes.asp), it mentioned "... that metadata (data about data) should be stored as attributes, and the data itself should be stored as elements." This helped clear up some of the confusion.

The second link included this code: `import xml.etree.ElementTree as ET` to be able to import the ElementTree for parsing the XML files.

Kai also gave me a link to his XML parsing example to look through: <https://github.com/kaiiam/amazon-continuation>

The remainder of the day included installing Anaconda, Ubantu, VSCode, and pip.

My first project will be continuing Kai's Amazon continuum metagenomes project. Eventually, the hope is that I will be able to parse json formatted data from the European Bioinformatics Institute EBI API.

### **05.30.19**

Really helpful: [XML in Python](https://docs.python.org/3/library/xml.etree.elementtree.html)

Ken helped me with relearning regular expressions. I was able to match integers, floats, values with units, and latitude and longitude. I need to also add one for the date as some are "2012-07-05", others are "08-May-2018", and so forth.

### **06.04.19**

I was able to write three regexs to catch the various formats of the collection_date in this particular file. I was able to add new keys and assign the desired value. For example, I split depth: 15 m into depth_Value: 15 and depth_units: m. I converted the various forms of latitude and longitude into their own columns in the correct decimal format. There were a few other attributes I considered trying to edit. The collection_time category has entries like "10:55" and "1055". I could attempt to standardize this category.

I was able to standardize the time category as well. It now prints in the format of "10:55". I was interested in separating the sample_cruise category into both the cruise name and time frame, but I am not sure if this is something that should be separated at the moment.

**Here** is the final produced [tsv file for the Amazon Continuum Metagenome](https://github.com/shelbynelson/summer-internship/blob/master/amazon-continuum/amazon_cont_all.tsv) XML file.

### **06.05.19**
I parsed the next xml file for Baltic Sea Surface Water Metagenome Project pretty easily. Initially, I was having trouble getting the information from the nested tags, but I drew a little flow chart to see which tags were nested into which area which helped when iterating over certain elements in the file.

**Here** is the final produced [tsv file for the Baltic Sea Surface Water Metagenome](https://github.com/shelbynelson/summer-internship/blob/master/baltic-sea-surface-water/baltic_sea_all.tsv) XML file.

The next assignment I am working on is the Arctic Ocean Metagenome file and this file is not as consistent as the other two files I have already done. Its challenging to parse certain tag, value pairs when the values vary so much. For example, sometimes in the date columns they enter something like '42282', which is clearly not a date. Also how my code currently works, it accidentally mixes up dates and puts them in different columns, so I think it has to do with my if statements, but I need to fix those columns. There are a few other columns that id be interested in parsing, but apparently my current code is mixing data which is awful. So fixing that will be next task.

### **06.18.19**

I think for now, I am putting the previous project of parsing the Arctic Ocean Metagenome file on hold and focusing on a new project. My new task is to parse a JSON file of the first project I did (Amazon Continuum) and see if the output is the same or different than my original XML parser. I am trying to use the same logic as the XML parser to be able to iterate over the different keys and values through the JSON file. Right now I am just printing the different sections of the file just to see if I can understand how the data is formatted and how I can access various pieces of data. I used Kai's command: `curl -X GET "https://www.ebi.ac.uk/metagenomics/api/v1/studies/PRJNA237344/samples" -H  "accept: application/json"`, to get the JSON data and I made it into a .txt file and also a .json file. There were hidden carriage returns and newlines throughout the file, so Ken gave me the following two methods of taking those characters out so that the json library could read/decode the file. The first method: 

      perl -pe 's/\r\n//g’ amazon.json > fixed.json 

This method needs to be used on the command line before even running the program. 

The second method:

     import json
     import re
      
     data = open('amazon.json').read()
     print(json.loads(re.sub('[\r\n]', '', data)))
This method is used within the code and in my opinion, this is a "better" way to catch these errors in the file instead of manually having to change the file beforehand.

I was finally able to parse through the file and put it into a dictionary to be able to make the data frame. I went through and fixed very obvious errors, like for example if the units were null, my code would still make that units column. For whatever reason, I can't delete the "host-tax-id" or "species" columns, so those are both just empty columns. I went through and changed anywhere it said "&micro;" to the mu unicode. I also changed the degree units to just have the letter unit. There were a few other sections of the JSON file that I wasn't sure if it needed to go into the .tsv file. Like "links", "relationships", "runs", and "studies". If these are important, it is not difficult to go back and add these parts.


### **06.19.19**

Today, I took on the project/idea of parsing through the coral reef biome JSON files. I wrote a program that got the JSON file from each page of the samples in the coral reef biome and then parsed the data to output one large 700-lined dataframe. 

**Here** is the link to a [working output of all of the samples](https://github.com/shelbynelson/summer-internship/blob/master/coral-reef/coral_reef_all_pgs_output.tsv) for the coral reef.

I realized after rereading the instructions that Kai gave me, that I didn't really do what he asked, so I started to add code to my current program to be able to sort through the samples by various search/keyword terms. This will be something I continue to work on again next week.

### **06.25.19**

I worked a shorter day today and I went back to the assignment I worked on on 6.18.19. Based off Kai's guidance, I went back through and added the extra data that was with each sample. I currently added each key and value pair in the sections like runs, links, relationships, biome, and studies. So in the .tsv file I simply put the sections in the column titles, like for example, to get to the biome link, it would be relationship>biome>links>related>'The link', so I titled the column relationships links biome and so forth for the various links. I could try and combine the code I worked on last week on 6.19.19 to be able to "get" the JSON file from each of these links and then get the data from there. There is a lot of repeat information in each link, so I was considering making different .tsv files for each link in particular, but this might not be useful and I will need to ask. 

### **06.26.19**

Today was a busy day. Initially in the day, I ran my program the same way I had for the past two days and it no longer worked. Ken was telling me the other day to not expect the code to read the file in the same order. I am specifically referring to when I was parsing a line like 'key: latitude, value: 54.61, unit: null'. I originally was parsing it to have the first loop catch key second catches value and third catches unit, but when I would run the program it would sometimes read it in a different order like unit, value, and key. Anyways, I apparently coded my parser in a similar way by having a counter and if the counter was a certain number, it would do some action and today, the file was read differently and therefore did not work. This was an extremely simple fix. I just changed those if statements into 'if key == 'data':' and everything worked exactly the same again. Just for testing purposes, I decided to run the Baltic JSON file through this parser and it worked! Although there are multiple columns that have the same data values but different column headers like 'environment (material)' and 'environment-material'. I talked with both Ken and Alise and they suggested that having the code parse the file is "good enough" for now, because normalizing the columns with regexs and other methods would be too large of a task at the moment. 

**Here** is the link to the [Amazon Continuum samples](https://github.com/shelbynelson/summer-internship/blob/master/amazon-continuum-json/amazon_final_data_output.tsv) parsed without similar/repeat columns like "collection date" and "collection-date".

**Here** I made a new program called [json_parser.py](https://github.com/shelbynelson/summer-internship/blob/master/amazon-continuum-json/json_parser.py), which parses a JSON file from EBI MGNIFY and spits out the raw unedited columns and data. The following two links include the amazon and baltic files that I have been working on in the raw parsed form.

**Here** is the link to the [Amazon Continuum samples](https://github.com/shelbynelson/summer-internship/blob/master/amazon-continuum-json/raw_parsed_output_amazon.tsv) parsed raw including similar/repeat columns like "collection date" and "collection-date".

**Here** is the link to the [Baltic Sea samples](https://github.com/shelbynelson/summer-internship/blob/master/amazon-continuum-json/raw_parsed_output_baltic.tsv) parsed raw including similar/repeat columns like "collection date" and "collection-date".

My project focus has shifted from trying to generalize the JSON parser to trying to get the parsed output from an XML file and a JSON file to compare the amount of samples in each file. For example, comparing the output from the [XML Amazon file](https://github.com/shelbynelson/summer-internship/blob/master/amazon-continuum/amazon_cont_all.tsv) with the [JSON Amazon file](https://github.com/shelbynelson/summer-internship/blob/master/amazon-continuum-json/raw_parsed_output_amazon.tsv). Alise suggested getting the biosample name like 'SAMN02628401' and possibly listing which ones are not in which file. Also, I could compare the number of fields and possibly list the column headers (the keys) that are missing in the different files. Actually, a more useful method would be checking if a file has certain columns. For example, the code could check if the file is missing latitude or something in particular. For now, I will look for, compare, and print the differences in the biosample names between the two types of file outputs. 

The program I have right now finds all of the biosample names for both files and then for testing and debugging purposes, it prints the sample names that are in both, all of the samples, and then the samples that are not in both of the files as well as the number of samples that are in each. 

    in_both = first_file_d.intersection(sec_file_d)
    all_samples = first_file_d.union(sec_file_d)
    not_in_both = all_samples - in_both

I used intersection and union to be able to find the differences. Ideally, I want to find exactly which file doesn't have which samples. I will have to look into this further.

### **07.02.19**

As of right now, the program comparing the .tsv outputs from the XML and JSON file accepts two .tsv files and works like this:

    $ ./compare_xml_json.py raw_parsed_output_baltic.tsv baltic_sea_all.tsv

Here is the output:

    There are 25 samples in raw_parsed_output_baltic.tsv
    
    There are 37 samples in baltic_sea_all.tsv
    
    There are 0 samples in raw_parsed_output_baltic.tsv file that are not found in baltic_sea_all.tsv file:
    
    There are 12 samples in baltic_sea_all.tsv file that are not found in raw_parsed_output_baltic.tsv file:
    ['SAMN03351365', 'SAMN03351397', 'SAMN03351409', 'SAMN03351406', 'SAMN03351415', 'SAMN03351399', 'SAMN03351395', 
    'SAMN03351378', 'SAMN03351418', 'SAMN03351369', 'SAMN03351411', 'SAMN03351359']

It prints the total number of samples in both files and then lists the samples that are in the first file and that are not in the second file and vice versa. I am considering just writing this information to a text file so that it can be read easier. My next part of this is to check for certain columns, but I think I might want to redo the format of how I am printing the information. Specifically, to print all the info about the first file and then all the info about the second one that way it is clear to see what is and is not missing from each individual file. 

I changed the program to write the output to the [comparison_output.txt](https://github.com/shelbynelson/summer-internship/blob/master/comparing-xml-json/comparison_output.txt) file. So that a user would ideally not be confused, the program now prints the following to the terminal: `The output has been written to "comparison_output.txt"`

I tinkered around and was trying to get the number of columns but every time, it would print the columns and then the rest of the code wouldn't work. I tried a few different methods for getting the length of the first line in the tsv file, but ultimately I had to revert it back to it's original code.

### **07.03.19**

My new assignment: learning R programming. Eventually, the goal is to make a class so that HurwitzLab can use their themed colors and fonts when making plots and graphs in R. I began by taking the [Introduction to R for Data Science](https://www.edx.org/course/introduction-to-r-for-data-science-3) course from edX. Unfortunately, none of the exercises or practice problems were available, so I just opened RStudio and practiced along with the video instructor. I also realized my version of R was out of date and went through quite a hassle to update it, but in the end, it was successful. I practiced plotting small data frames and messed around with the different parameters that they have available. I want to look for more course guides to help learn the visualization aspect a bit more.

### **07.09.19**

Today, Alise showed me the [R for Data Science](https://r4ds.had.co.nz/) book and it is extremely more informative in comparison to the online courses I took last week. The following two plots are just simple lines of code that can create these detailed graphs and charts. The data for both of these are loaded in from data(), which I am using until I feel comfortable with using other data. The first plot is about miles per gallon for cars and the second plot is about the cut of a diamond.

Scatterplot and smooth line:

      ggplot(data = mpg,mapping = aes(x=displ,y=hwy,color=drv)) + geom_smooth()+ geom_point()

![Plot](https://github.com/shelbynelson/summer-internship/blob/master/R-practice/CarsData.jpeg)

Bar chart:

     ggplot(data=diamonds)+geom_bar(mapping=aes(x=cut,fill=color))

![Bar Plot](https://github.com/shelbynelson/summer-internship/blob/master/R-practice/DiamondData.jpeg)

### **07.10.19**

Today, I continued reading the book and learned more about mutating data to find averages and other stats about the data.

I thought I would take my first stab at a TidyTuesday, this week's is the [Women's World Cup Results](https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-07-09). I decided to just use the data from team USA. In particular, I plotted each score from each game per year from the range of data (1991-2019). I also added the smooth line/trendline. I also finally figured out how to add titles, subtitles, and change the axis labels. The following is the code I used to generate the plot:

     ggplot(data = filter(wwc_outcomes,team=="USA"))+geom_point(mapping=aes(x=year,y=score),color="red")+geom_smooth(mapping=aes(x=year,y=score),se=FALSE)+labs(title="USA's Women's World Cup Scores",subtitle= "1991-2019",x="Year",y="Score")

![TT Plot](https://github.com/shelbynelson/summer-internship/blob/master/tidytuesday/070919/USA_WWC_Scores.jpeg)

I also finally made it into an [R script](https://github.com/shelbynelson/summer-internship/blob/master/tidytuesday/070919/USA_WWC_Script.R), which can be run to reproduce the plot above.

### **07.16.19**

Here's a [link](https://github.com/jmcastagnetto/tidytuesday-kludges/tree/master/2019-07-09-womens_world_cup_results) to jmcastagnetto's plots and code for making a "lollipop" chart and a ggridges plot, for my own future reference.

[This](https://github.com/catrwilliams/rprojects/blob/master/tidytuesday/Womens_World_Cup.Rmd) is great for seeing how to set a theme by catrwilliams.

I spent the beginning of the day looking through #tidytuesday on Twitter. Specifically, I was trying to read their code to see how much of it I could understand based off of the book. The above links, plus others I did not link, helped me to understand how some of the packages and functions work together to create really unique plots.

For the remainder of the day, I took a stab at a past tidytuesday: [UFO Sightings](https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-06-25). It had thousands of observations across the world with other information like UFO shape size, time it happened, and the length of the encounter. I chose to filter the data by United States>Arizona>Tucson> and then between 1990-2015. The following is what my very initial plot looked like:

![Initial Plot](https://github.com/shelbynelson/summer-internship/blob/master/tidytuesday/062519/Tucson_UFO_initial_plot.jpeg)

Then after a lot of time looking at various help pages, I was able to get this plot:

!["Final" Plot](https://github.com/shelbynelson/summer-internship/blob/master/tidytuesday/062519/Tucson_UFO_Sightings_90-15.jpeg)

Here is the [code](https://github.com/shelbynelson/summer-internship/blob/master/tidytuesday/062519/UFO_sightings.R) for the above plot. I do really like how it is basically four lines of code and it could probably be reduced to three lines. The first line for getting the data, second for tidying/transforming the data, and the third for creating the plot.

There are still quite a few things I don't understand/know how to do. I wasn't able to change the legend title without changing the data.frame's column header, but then that would mess up the data. Also, I went to install ggimage, but apparently you have to jump through hoops if you're going to do that, so I will have to try that at another time. I think tomorrow, I will try creating a theme that can be used universally within HurwitzLab, like Alise originally wanted/intended!

Some other links for me:

[Modifying Themes](https://ggplot2.tidyverse.org/reference/theme.html)

[Predefined Colors](http://sape.inf.usi.ch/quick-reference/ggplot2/colour) 

[Point Shapes](http://www.sthda.com/english/wiki/ggplot2-point-shapes)

[How to use Lubridate](https://lubridate.tidyverse.org/)

### **07.17.19**

Today, I put together the Hurwitz Lab Theme! Through lots of trial and error, I was able to pick out a color scheme as well as set parameters for the plots. I am starting to make a "guide" for the theme, which can be found [here](https://github.com/shelbynelson/summer-internship/blob/master/hurwitz-lab-theme-r/Hurwitz-Theme.md). I need to clean up the code, finish the guide, and post the code in an easily digestible way. This is a mission for next week.

### **07.23.19**

I have finished the [theme code](https://github.com/shelbynelson/summer-internship/blob/master/hurwitz-lab-theme-r/Hurwitz_Theme_Code.R) and the [documentation](https://github.com/shelbynelson/summer-internship/blob/master/hurwitz-lab-theme-r/Hurwitz-Theme.md).

I will now begin a new project that involves everything I have learned over this internship. I will first parse a file, followed by plotting it in R, and making a markdown of the data and plots. 

### **07.24.19**
