## **Welcome to the csv-data-analyze wiki!**

CSV-Data-Analyze is an Python3-Project of Ricky Helfgen.

_This project is open source and is subject to the guidelines of GPL V3._

**csv-data-analyze.py** tool works on shell.(this keeps it simple, but functions are strong)

It is necessary to install the following additional the packages:

* -Pandas,
 `pip install pandas`
 (ubuntu: sudo apt install python3-pandas) 
* -Matplotlib,
 `pip install --user matplotlib`
 (ubuntu: sudo apt install python3-matplotlib) 
* -os,
 `pip install os-sys` 
* -scipy,
 `pip install scipy` 
* -numpy
 `pip install numpy`
* -seaborn
 `pip install seaborn`
* -outlier
 `pip install outlier_utils` 
 (or linux / download package / unzip / sudo python3 setup.py install)
* -statsmodels
 `pip install statsmodels`

The 'Easy Way' to use the program is to use the Anaconda Environment [Anaconda Installation](https://www.anaconda.com/ "Anaconda's Homepage")

Anaconda run on Windows/Linux and MacOS
Downloadlink: https://www.anaconda.com/products/individual

After installation:

1. Start the Anaconda-Software
2. Change into the Enviroments area (left side menu)
3. Push the triangle behind the base(root) Button
4. Select 'Open Terminal'
5. Input command: conda install pip
6. Input command: pip intall outlier-utils


Currently functions:
Root-functions:
*    -read CSV-File with overview of csv files in the root folder /done
*    -set properties of the table: 
*   *   -includes an preview of the CSV-document / done
* *     -setting data type / done
* *     -set filter is possible / done

Table-functions:
  * - Preview
*      * -single preview /done
* *      -datatype /done
* *      -missing data view / done
* *      -show table in HTML-Browser / done
*   - append csv-file / done
*   - merge csv-file / done
*   - filter table / still open

Statistics Analyze:
  * - simple descriptive statistics / done
*       -all columns / done
*       -only numerical data's / done
*       -one column only / done
*   -graphical view
*       -bar chart /done
*       -pie chart / done
*       -histogram /done
*       -QQ-Plot / done
*       -Line Chart / done
*       -Group Plot / done
*       -scatter Plot / done
*       -categorical Plots / done
*       -MR-Chart / done
   * -tests
*        -shapiro test to normal-distribution / done
*        -correlation between value of all columns /done
*        -t-test /done
*        -f-test / done
*        -ANOVA
*            - one way / done
*            - two way / done
*        -Outlier Test / done
   * - Capability Analysis (includes Graph and Values) /done
   * - linear regression Analysis (includes Graph and Values / done
   * - MSA
*        -V1 / done
*        _V2 / done
More Infos under:

german language:

[HowTo Side of csv-data-analyze]

(http://www.reh-webdesign.de/csv-data-analyze/howto/csv-data-analyze-de.html)

english language:

[HowTo Side of csv-data-analyze]

(http://www.reh-webdesign.de/csv-data-analyze/howto/csv-data-analyze-en.html)
