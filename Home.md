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

#### How to fill na with aggregates from another column

The idea is to get a temporary dataframe grouped by target column with an aggregate value. Then we can left join the grouped dataframe with the original one. And finally we can apply coalesce transformer to fill empty value with aggregates. 

The idea was explained at StackOverlow post [PySpark: Fill NAs with mode of column based on aggregation of other columns](https://stackoverflow.com/questions/65928710/pyspark-fill-nas-with-mode-of-column-based-on-aggregation-of-other-columns)

### Git 

To checkout remote branch locally:

`git checkout --track origin/<branch-name>`

## References

- [Learning Apache Spark with Python](https://runawayhorse001.github.io/LearningApacheSpark/index.html)