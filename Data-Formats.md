In addition to these formats, a reader exists for mol2 format molecule files. We hope to have a KML shape file format for GIS boundaries ready for primetime in the near future.

## CSV format

Commas, tabs, and whitespace can all be used as delimiters. CSV files should have a row of headers at the top, this will define the column names in the UnstructuredData format. Each row should be a new point.

## WOD Unstructured Format

The first line should begin with the word header, followed by the headers for each column.

This is followed by blocks of data representing different CSV sets, beginning with a line starting with the word "data" followed on the same line by an optional string comment, and with the final line consisting of the word end. In between should be columns of data in CSV format.

```
header x y z w s r
data 1.0
1.0 2.0 7.0 0.0 0.5 6.0
2.0 1.0 3.0 0.25 0.5 6.0
3.0 20.0 4.0 0.5 0.5 6.0
4.0 3.0 -3.0 1.0 0.5 6.0
end
data 2.0
1.0 2.0 3.0 0.0 0.25 6.0
2.0 3.0 5.0 0.5 0.1 6.0
5.0 4.0 -2.0 0.75 0.01 6.0
4.0 5.0 4.0 1.0 1.0 6.0
end
```

## WOD Structured Format

The beginning of WOD structured data files should consist of dimension definitions, where the first line has the word dimension, followed by the dimension name, followed by the number of points.
Values of the dimension follow in order after, any number per line is acceptable.
The dimension block ends iwth the word end on a single line.

Dimensions are entered in order of slowly changing to rapidly changing in  your variables (e.g. if you have data as a function of x and y, stored in an array such that value[i*ny+j] is f(x[i],y[j]), then you should define x first and y second in the file)

This is followed by variables, entered as a flat array as above. A variable block starts with one line with the word variable followed by the variable name, additional lines with the values of the variable, followed by a line containing the word end.

```
DIMENSION x 64
-10 -9.68254 ... 9.68254 10 
END
DIMENSION y 64
-10 -9.68254 -9.36508 ... 9.36508 9.68254 10 
END
DIMENSION z 64
-10 -9.68254 -9.36508 ... 9.36508 9.68254 10 
END
VARIABLE a
0.0368832 0.0392613 0.0417086 
...
1.9055e-13 1.14824e-13 8.30842e-14 
END
```

## C2D Format

Structured 2D grids can be uploaded to World of Data using the following format. A single DIMENSION line defines the names of the dependent variables, rows first, columns second. The first row consists of the variable name followed by each column dependent variable value. Each following row starts with the row dependent variable value followed by dependent variable data. The phrase "NEWVAR" can be used to separate multiple variables with the same grid in a single file. Duplicate grid information for additional variables is ignored. Consider the following sample format for z = x + 2y and w = x - 2y. Standard delimiters are allowed, however multiple spaces or spaces following another delimiter will be treated as a single delimiter.

```
DIMENSION Y X
z 1 2 3
1 3 4 5
2 5 6 7
3 7 8 9
NEWVAR
w  1  2  3
1 -1  0  1
2 -3 -2 -1
3 -5 -4 -3
```
