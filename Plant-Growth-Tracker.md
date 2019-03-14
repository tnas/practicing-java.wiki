## Assignment ([pt_BR](https://github.com/tnas/practicing-java/wiki/Rastreador-de-Crescimento-Vegetal))

Define the following arrays at the beginning of your main method. The code can be copied and pasted into your program as is. They are integer arrays of length 12 and are initialized with the data we will be using later on. These arrays store the average temperature and rainfall in San Francisco, for months 0 to 11, representing January to December respectively:

```
int [] avgTemp = {46, 48, 49, 50, 51, 53, 54, 55, 56, 55, 51, 47};
int [] avgRain = {5, 3, 3, 1, 1, 0, 0, 0, 0, 1, 3, 4};
```

You are starting to grow a new plant in month 0 and tracking its growth for one year. Your program should keep track of the number of inches the plant will grow in month i, storing this value in an array of length 12 called **newGrowth**.

First, your program should prompt the user to enter the following variables indicating the tolerances of the plant. These will be used to compute how quickly the plant can grow, if at all, in a given month. Assume all of these variables are integers for simplicity.

* Minimum and maximum temperature for the plant
* Minimum rainfall for the plant

```
> Enter minimum temperature for plant: 47
> Enter maximum temperature for plant: 60
> Enter minimum rainfall for plant: 0
```

For each month i from 0 to 11, calculate newGrowth[i] using the following procedure:

If the average temperature for month i is < the minimum or > the maximum, set newGrowth[i] to
-1 (plant dies).

Otherwise, set newGrowth[i] to the average rainfall for month i minus the minimum rainfall for
the plant.

The plant starts at height = 0 inches. For each month, calculate the height of the plant at the end of the month, and print a table as shown in the sample runs below. Display the month, the average temperature, the average rainfall, the new growth, and the height of the plant at the end of that month. Note that the height of the plant never becomes negative; the smallest height attained is always zero.

**Example Output 1:**

```
> Enter minimum temperature for plant: 47
> Enter maximum temperature for plant: 60
> Enter minimum rainfall for plant: 0
> Month Temp Rain Growth Height
> 0      46   5    -1      0
> 1      48   3     3      3
> 2      49   3     3      6
> 3      50   1     1      7
> 4      51   1     1      8
> 5      53   0     0      8
> 6      54   0     0      8
> 7      55   0     0      8
> 8      56   0     0      8
> 9      55   1     1      9
> 10     51   3     3     12
> 11     47   4     4     16
```

**Example Output 2:**
```
> Enter minimum temperature for plant: 45
> Enter maximum temperature for plant: 60
> Enter minimum rainfall for plant: 1
> Month Temp Rain Growth Height
> 0      46   5     4      4
> 1      48   3     2      6
> 2      49   3     2      8
> 3      50   1     0      8
> 4      51   1     0      8
> 5      53   0    -1      7
> 6      54   0    -1      6
> 7      55   0    -1      5
> 8      56   0    -1      4
> 9      55   1     0      4
> 10     51   3     2      6
> 11     47   4     3      9
```

**Example Output 3:**
```
> Enter minimum temperature for plant: 50
> Enter maximum temperature for plant: 60
> Enter minimum rainfall for plant: 2
> Month Temp Rain Growth Height
> 0      46   5     -1     0
> 1      48   3     -1     0
> 2      49   3     -1     0
> 3      50   1     -1     0
> 4      51   1     -1     0
> 5      53   0     -2     0
> 6      54   0     -2     0
> 7      55   0     -2     0
> 8      56   0     -2     0
> 9      55   1     -1     0
> 10     51   3      1     1
> 11     47   4     -1     0
```
