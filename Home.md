Welcome to the yp11-pyspark-training wiki!

## Lessons learned

### PySpark

#### How to find and count empty records ([Source](https://sparkbyexamples.com/pyspark/pyspark-find-count-of-null-none-nan-values/))

In case if a dataframe has no string columns we can do this way

    from pyspark.sql.functions import col, isnan, when, count
    df.select([count(when(isnan(c) | col(c).isNull(), c)).alias(c) for c in df.columns]
       ).show()

Having a string columns requires a check for empty strings, literal "None" or "NULL". So we have to extend the check as following:

    df2 = df.select([count(when(col(c).contains('None') | \
                                col(c).contains('NULL') | \
                                (col(c) == '' ) | \
                                col(c).isNull() | \
                                isnan(c), c 
                               )).alias(c)
                        for c in df.columns])

### Git 

To checkout remote branch locally:

`git checkout --track origin/<branch-name>`
