<h2>Project Description</h2>
<p>This project will look into the recommended stock buys from Jim Cramer's "Mad Money" to determine the performance of his picks. This project compares Cramer's 1, 3, and 6 month performance to the SPY and the QQQ with respect to before and after the pandemic. The analysis can be found on reddit at this <a href="https://www.reddit.com/r/wallstreetbets/comments/m7hygi/jim_cramer_professional_stock_picker_or/">link</a>. The text files contain additional data that may be processed in the future for future analysis that includes runup data, day, week, and year data, as well as show segment and pick dates.</p>
<p>All data for this project has been compiled from <a href="https://madmoney.thestreet.com/screener/index.cfm">Jim Cramer's Mad Money stock picker</a></p>

<h2>Files and Update Log</h2>
<p>Quick overview of files:</p>
<ul>
  <li>dateMaster.txt is the file with all available dates for stock picks</li>
  <li>rawStocksCramer.txt is the file with the raw input data for CleanTXT.py to format</li>
  <li>buyStocksCramerFormatted.txt is the file with the formatted buy recommendations</li>
  <li>CleanTXT.py is the script that takes the raw html data from the stock picker and formats it</li>
  <li>threeandsixmonth.py generates a text file called "data_3M6M.txt" that contains 3 and 6 month percent
      increases in price for Cramer's picks</li>
  <li>stockFunctions.py contains helper functions/definitions. See file header and function headers
      for more information</li>
  <li>SPY_QQQ.py generates a text file called SPY_QQQ.txt that contains 1, 3, and 6 M percent increases
      in price for $SPY and $QQQ</li>
  <li>SPY_QQQ.txt - see above</li>
  <li>histogram.py generates KDE plots comparing Cramer, $SPY, and $QQQ</li>
  <li>data_3M6M.txt - see above</li>
  <li>analysisTXT.py generates a text file called "analysis.txt" that includes price increases of 1 day, 1 week, 1 month, 1 year, and runup price increases for 1 week and 1 month on top of the data from "buyStocksCramerFormatted.txt".</li>
  <li>buyStocksCramerFormattedHeaderless.txt is the same as buyStocksCramerFormatted.txt with the header removed for easier processing</li>
  <li>analysis.txt - see above</li>
  <li>the .PNG files are the 1,3, and 6 M plots with respect to pre and post pandemic</li>
</ul>

<p></p>

<p>Update Log:</p>
<ul>
  <li> 3/13/21: pushed formatted "Mad Money" buy data along with .py formatting script</li>
  <li> 3/17/21: pushed all files to repo, see descriptions and in-file headers for what they do</li>
</ul>