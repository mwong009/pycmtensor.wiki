# Quick start guide

Follow the steps below and learn how to use PyCMTensor to estimate a discrete choice model. In this tutorial, we will use the London Passenger Mode Choice (LPMC) dataset ([pdf](https://transp-or.epfl.ch/documents/technicalReports/CS_LPMC.pdf)). Download the dataset [here](http://transp-or.epfl.ch/data/lpmc.dat) and place it in the working directory.

## Importing data from csv

Import the PyCMTensor package and read the data using `pandas`:

```python
import pycmtensor
import pandas as pd

data= pd.read_csv("lpmc.dat", sep='\t') 
```

Optional: Using Pandas, you can make modifications and selections to the dataset using indexing operators `[]` and `.` we are going to use `"travel_year"==2015`:

```python
lpmc = data[data["travel_year"]==2015]
```

## Create a dataset object

From the `pycmtensor` package, import the `Dataset` object, which stores and manages the tensors and arrays of the data variables. Denote the column name with the choice variable in the argument `choice=`:

```python
from pycmtensor.dataset import Dataset
ds = Dataset(df=lpmc, choice="travel_mode")
```

The `Dataset` object takes the following arguments:

- `df`: The `pandas.DataFrame` object
- `choice`: `str` The name of the choice variable found in the heading of the dataframe

Optional arguments are:

- `shuffle`: `[True|False]`. Whether the dataset should be shuffled or not

!!! note
    The range of alternatives should begin with `0`, if not, an error might be raised during model training.

#### (Optional) Scaled variables

Before proceeding with model training, it might be beneficial to scale your variables, especially if they have different ranges. This can help the model converge faster and might result in a better performance. 

For example, to apply a scaling of 100 to the `dur_walking` variable using Pandas:

```python
lpmc["dur_walking"] = lpmc["dur_walking"].div(100)
ds = Dataset(df=lpmc, choice="travel_mode")
```

Note: Scaling is optional and might not always result in better performance. It's recommended to experiment with and without scaling to see what works best for your specific use case.

## Split the dataset

Next, we'll divide the dataset into training and validation subsets. The `frac=` parameter determines the proportion of data allocated to the training set, with the remainder going to the validation set.

```python
ds.split(frac=0.8)  # Allocates 80% of the data to the training set. The remaining 20% is used for validation
```

Alternatively, you can specify the number of samples for the training set using the count parameter:

```python
ds.split(count=3986)  # Sets 3986 samples for training
```

Upon execution, you should see an output indicating the number of samples in the training and validation sets.

Output:

```bash
[INFO] n_train_samples:3986 n_valid_samples:997
```

**Note**
> Splitting the dataset is optional. If `frac=` is not given as an argument, both training and validation dataset will use the same samples.
