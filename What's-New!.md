**Version 0.4**
- Created preprocessing plugin with features like removing special characters, converting to lowercase, removing stopwords and stemming.
- Stemming now has a language option. It is set to Auto Detect by default and will detect the language of each input file individually and choose the appropriate stemmer algorithm. The user can also manually select the language of the files.
- Fixed the console log. Now all the plugins can update the context and the console log will pick up the changes and display to the user.
- Fixed return code bug: return code gets overwritten and hence the last error message keeps getting displayed. Fixed

**Version 0.3**

Added a Welcome Page, which informs the user about the latest version and the changes.<br/>
Removed Sample demo parts from the GUI.<br/>
Added Porter 2 stemming option.<br/>
Made LIWC-style Stemming optional<br/>
Added SPSS Raw Data Output Format.<br/>
Added option to calculate Category-wise Word Distribution for each file.<br/>
Added Word Count (WC), Average Words per Sentence (WPS)and Percentage of words longer than 6 letters (Sixltr) to the output features.<br/>
Modified Percentage calculation of categories based on LIWC<br/>
Category Count now counts total words and not unique words.<br/>
Added Basic Weka NaiveBayes Classifier Implementation<br/>
Modified the Plugin menu with placeholders for adding/removing plugins and setting global options.<br/>
Added Utilities Menu for Wordcount plugin and Classifiers menu for classifier plugins<br/>
Fixed Package Names and Build Errors<br/>
Created github repository and committed the code<br/>

