#-------------------------------------------------------------------------3-5
# User Written Funcions

mysummary <- function(x, npar = TRUE, print = TRUE) {
  if (!npar) {
    center <- mean(x); spread <- sd(x) 
  } else {
    center <- median(x); spread <- mad(x) 
  }
  if (print & !npar) {
    cat("Mean =", center, "\n", "SD =", spread, "\n")
  } else if (print & npar) {
    cat("Median =", center, "\n", "MAD =", spread, "\n")
  }
  result <- list(center = center, spread = spread)
  return(result)
}

set.seed(123)
x <- rpois(n = 500, lambda = 4) 
y <- mysummary(x)
y <- mysummary(x, npar = FALSE, print = FALSE)

debug(mysummary)
y <- mysummary(x)

#-------------------------------------------------------------------------7-9
#Cross Tabulation

data(infert, package = "datasets")
head(infert)

library(gmodels)
ct <- CrossTable(infert$education, infert$age)

library(catspec)
ctab(Titanic, type = 'n')
#-------------------------------------------------------------------------15

library("data.table")
mydata <- fread("Data_flights_2014.csv")
dim(mydata)
names(mydata)
head(mydata)
#-------------------------------------------------------------------------16
data1 <- mydata[ , origin]       # returns a vector

data1 <- mydata[ , .(origin)]    # returns a data.table
# OR
data1 <- mydata[ , list(origin)] # returns a data.table

# It can also be written like data.frame way

data1 <-  mydata[, c("origin"), with=FALSE]
# Keeping a column based on column position

data2 <- mydata[, 2, with=FALSE]
# In this code, we are selecting second column from mydata.

data3 <- mydata[, .(origin, year, month, hour)]

# Keeping multiple columns based on column position
data4 <- mydata[, c(2:4), with=FALSE]

#-------------------------------------------------------------------------17
# Dropping a Column
data5 <- mydata[, !c("origin"), with=FALSE]


# Dropping Multiple Columns
data6 <- mydata[, !c("origin", "year", "month"), with=FALSE]

# Keeping variables that contain 'dep'
data7 <- mydata[,names(mydata) %like% "dep", with=FALSE]

#-------------------------------------------------------------------------18

# Renaming a variable 'dest' to 'destination'
setnames(mydata, c("dest"), c("Destination"))

# To rename multiple variables
setnames(mydata, c("dest","origin"), c("Destination", "origin.of.flight"))

#-------------------------------------------------------------------------19
# Filter based on one variable
data8 <- mydata[origin == "JFK"]

# Select Multiple Values

# Filter all the flights whose origin is either 'JFK' or 'LGA'
data9 <- mydata[origin %in% c("JFK", "LGA")]

#-------------------------------------------------------------------------20
# Exclude Values
data10 <- mydata[!origin %in% c("JFK", "LGA")]

data11 <- mydata[origin == "JFK" & carrier == "AA"]

#-------------------------------------------------------------------------21
# Faster Data Manipulation with Indexing

# Indexing (Set Keys)
setkey(mydata, origin)
data12 <- mydata[c("JFK", "LGA")]

#-------------------------------------------------------------------------22
setkey(mydata, origin, dest)

# First key column 'origin' matches "JFK" and 
# second key column 'dest' matches "MIA"
mydata[.(c("JFK","LGA"), "MIA")]
# which is equivalent to 
mydata[origin == "JFK" & dest == "MIA"]

# To identify the column(s) indexed by
key(mydata)

#-------------------------------------------------------------------------23
# Sorting Data on ascending order
mydata01 = setorder(mydata, origin) 

# Sorting Data on descending order
mydata01 = setorder(mydata, -origin) 

# Sorting Data based on multiple variables
mydata03 = setorder(mydata, origin, -carrier)

# OR
mydata[order(origin)]
mydata[order(-carrier)]
mydata[order(origin, -carrier)]

#-------------------------------------------------------------------------24
# Adding single Column
mydata[, dep_sch := dep_time - dep_delay]

# Adding Multiple Columns
mydata[, c("dep_sch","arr_sch") := 
         list(dep_time - dep_delay, arr_time - arr_delay)]
# OR
mydata[, ':=' (dep_sch = dep_time - dep_delay, 
               arr_sch = arr_time - arr_delay)]

# Delete a columns
mydata[, c("dep_sch","arr_sch") := NULL]

# Update row values
mydata[, origin == 'EWR', origin = 'EWR_NEW']

#-------------------------------------------------------------------------25
# Method I :    
mydata[, flag:= 1*(distance < 1000)]
# Method II :   
mydata[, flag:= ifelse(distance < 1000, 1,0)]
# It means to set flag = 1 if distance < 1000. Otherwise, set flag = 0

# How to write Sub Queries (like SQL)

mydata[, dep_sch := dep_time - dep_delay][,.(dep_time,dep_delay,dep_sch)]
# First, we are computing scheduled departure time and 
# then selecting only relevant columns.

#-------------------------------------------------------------------------26
# Summarize or Aggregate Columns

mydata[, .(MEAN = mean(arr_delay, na.rm = TRUE),
           MEDIAN = median(arr_delay, na.rm = TRUE),
           MIN = min(arr_delay, na.rm = TRUE),
           MAX = max(arr_delay, na.rm = TRUE))]
# output
#        mean median  min  max
# 1: 8.146702     -4 -112 1494

mydata[, .(mean(arr_delay), mean(dep_delay))]

mydata[, lapply(.SD, mean), 
       .SDcols = c("arr_delay", "dep_delay")]
# In this case, we are calculating mean of two variables 
# arr_delay and dep_delay.

#-------------------------------------------------------------------------27
mydata[, lapply(.SD, mean)]

mydata[, sapply(.SD, function(x) c(MEAN = mean(x), 
                                   MEDIAN = median(x)))]

#-------------------------------------------------------------------------28
# Summarize by group 'origin
system.time(mydata[, .(mean_arr_delay = 
             mean(arr_delay, na.rm = TRUE)), 
       by = origin])


# Instead of 'by', you can use keyby = operator.

mydata[, .(mean_arr_delay = 
             mean(arr_delay, na.rm = TRUE)), 
       keyby = origin]

#-------------------------------------------------------------------------29
# Summarize multiple variables by group 'origin'

mydata[, .(mean(arr_delay, na.rm = TRUE), 
           mean(dep_delay, na.rm = TRUE)), 
       by = origin]

mydata[, lapply(.SD, mean, na.rm = TRUE),
       .SDcols = c("arr_delay", "dep_delay"), 
       by = origin]

#-------------------------------------------------------------------------30
setkey(mydata, "carrier")
#unique(mydata)

setkey(mydata, NULL)
#unique(mydata)
#-------------------------------------------------------------------------31
# Extract values within a group
mydata[, .SD[1:2], by = carrier]

# Select LAST value from a group
mydata[, .SD[.N], by = carrier]

#-------------------------------------------------------------------------32
DT <- data.table(A = 1:5)
DT[ , X := shift(A, 1, type = "lag")]
DT[ , Y := shift(A, 1, type = "lead")]

#-------------------------------------------------------------------------33
# considering days between 1 and 10
mydata[day %between% c(1,10)]

DT = data.table(Name=c("dep_time","dep_delay","arrival"), ID=c(2,3,4))
DT[Name %like% "dep"] 

#-------------------------------------------------------------------------34
# Merging / Joins
dt1 <- data.table(A = letters[rep(1:3, 2)], X = 1:6, key = "A")
dt2 <- data.table(B = letters[rep(2:4, 2)], Y = 6:1, key = "B")

## S3 method for class 'data.table'
# merge(x, y, by = NULL, by.x = NULL, by.y = NULL,
#       all = FALSE, all.x = all, all.y = all, 
#       sort = TRUE, suffixes = c(".x", ".y"))
	  	  
# Inner Join
merge(dt1, dt2, by = "A")

# Left Join
merge(dt1, dt2, all.x = TRUE)

# Right Join
merge(dt1, dt2, by = "A", all.y = TRUE)

# Full Join
merge(dt1, dt2, all = TRUE)
#-------------------------------------------------------------------------35
setDF(mydata)
setDT(mydata, key = "carrier")
#-------------------------------------------------------------------------37-38
#hw
names(ChickWeight) <- tolower(names(ChickWeight))
DT <- melt(as.data.table(ChickWeight), id=2:4) #
dcast(DT, time ~ variable, fun=mean)
dcast(DT, diet ~ variable, fun=mean)
dcast(DT, diet+chick ~ time, drop=FALSE)
dcast(DT, diet+chick ~ time, drop=FALSE, fill=0)
dcast(DT, diet ~ chick, drop=FALSE)

dt <- data.table(A = c(1,1:9), B = c("A",'B','B','C','C','C','D','D','E', 'E'),
 C = rnorm(n = 10))
dcast(dt, A ~ B, fun = NULL, value.var = "C")

# dt = data.table(x=sample(5,20,TRUE), y=sample(2,20,TRUE), 
#                 z=sample(letters[1:2], 20,TRUE), d1 = runif(20), d2=1L)
# # multiple value.var
# dcast(dt, x + y ~ z, fun=sum, value.var=c("d1","d2"))
# # multiple fun.aggregate
# dcast(dt, x + y ~ z, fun=list(sum, mean), value.var="d1")
# # multiple fun.agg and value.var (all combinations)
# dcast(dt, x + y ~ z, fun=list(sum, mean), value.var=c("d1", "d2"))
# # multiple fun.agg and value.var (one-to-one)
# dcast(dt, x + y ~ z, fun=list(sum, mean), value.var=list("d1", "d2"))
#-------------------------------------------------------------------------


#-------------------------------------------------------------------------42
DF = data.frame(x=rep(c("b","a","c"),each=3), y=c(1,3,6), v=1:9)
DT = data.table(x=rep(c("b","a","c"),each=3), y=c(1,3,6), v=1:9)
# basic row subset operations
DT[2]                          # 2nd row
DT[3:2]                        # 3rd and 2nd row
DT[order(x)]                   # no need for order(DT$x)
DT[order(x), ]                 # same as above. The ',' is optional
DT[y > 2]                      # all rows where DT$y > 2
DT[y > 2 & v > 5]              # compound logical expressions
DT[!2:4]                       # all rows other than 2:4
DT[-(2:4)]                     # same

# select|compute columns data.table way
DT[, v]                        # v column (as vector)
DT[, list(v)]                  # v column (as data.table)
DT[, .(v)]                     # same as above, .() is a shorthand alias to list()
DT[, sum(v)]                   # sum of column v, returned as vector
DT[, .(sum(v))]                # same, but return data.table (column autonamed V1)
DT[, .(sv = sum(v))]           # same, but column named "sv"
DT[, .(v, v*2)]                # return two column data.table, v and v*2

#-------------------------------------------------------------------------43

# subset rows and select|compute data.table way
DT[2:3, sum(v)]                # sum(v) over rows 2 and 3, return vector
DT[2:3, .(sum(v))]             # same, but return data.table with column V1
DT[2:3, .(sv = sum(v))]        # same, but return data.table with column sv 
DT[2:5, cat(v, "\n")]          # just for j's side effect

# select columns the data.frame way
DT[, 2, with = FALSE]          # 2nd column, returns a data.table always
colNum = 2
DT[, colNum, with = FALSE]     # same, equivalent to DT[, .SD, .SDcols=colNum]
DT[["v"]]                      # same as DT[, v] but much faster

# grouping operations - j and by
DT[, sum(v), by = x]           # ad hoc by, order of groups preserved in result
DT[, sum(v), keyby = x]        # same, but order the result on by cols
DT[, sum(v), by = x][order(x)] # same but by chaining expressions together

#-------------------------------------------------------------------------44

# fast ad hoc row subsets (subsets as joins)

DT["a", on = "x"]              # same as x == "a" but uses binary search (fast)
DT["a", on = .(x)]             # same, for convenience, no need to quote every column
DT[.("a"), on = "x"]           # same
DT[x == "a"]                   # same, single "==" internally optimised to use binary search (fast)
DT[x != "b" | y != 3]          # not yet optimized, currently vector scan subset
DT[.("b", 3), on = c("x", "y")]# join on columns x,y of DT; uses binary search (fast)
DT[.("b", 3), on = .(x, y)]    # same, but using on=.()
DT[.("b", 1:2), on=c("x", "y")]# no match returns NA
DT[.("b", 1:2), on=.(x, y), nomatch=0]      # no match row is not returned
DT[.("b", 1:2), on=c("x", "y"), roll=Inf]   # locf, nomatch row gets rolled by previous row
DT[.("b", 1:2), on=.(x, y), roll=-Inf]      # nocb, nomatch row gets rolled by next row
DT["b", sum(v*y), on = "x"]                 # on rows where DT$x=="b", calculate sum(v*y)


# all together now
DT[x!="a", sum(v), by = x]                  # get sum(v) by "x" for each i != "a"
DT[!"a", sum(v), by = .EACHI, on = "x"]     # same, but using subsets-as-joins
DT[c("b","c"), sum(v), by=.EACHI, on = "x"] # same
DT[c("b","c"), sum(v), by=.EACHI, on=.(x)]  # same, using on=.()

#-------------------------------------------------------------------------45

# joins as subsets
X = data.table(x=c("c","b"), v=8:7, foo=c(4,2))

DT[X, on = "x"]                       # right join
X[DT, on = "x"]                       # left join
DT[X, on ="x", nomatch = 0]           # inner join
DT[!X, on ="x"]                       # not join
DT[X, on = .(y <= foo)]               # NEW non-equi join (v1.9.8+)
DT[X, on = "y <= foo"]                # same as above
DT[X, on = c("y <= foo")]             # same as above
DT[X, on = .(y >= foo)]               # NEW non-equi join (v1.9.8+)
DT[X, on = .(x, y <= foo)]            # NEW non-equi join (v1.9.8+)
DT[X, .(x,y,x.y,v), on=.(x, y>=foo)]  # Select x's join columns as well
DT[X, on = "x", mult = "first"]       # first row of each group
DT[X, on = "x", mult = "last"]        # last row of each group
DT[X, sum(v), by = .EACHI, on = "x"]  # join and eval j for each row in i
DT[X, sum(v)*foo, by =.EACHI, on="x"] # join inherited scope
DT[X, sum(v)*i.v, by=.EACHI, on="x"]  # 'i,v' refers to X's v column
DT[X, on = .(x, v >= v), sum(y)*foo, by = .EACHI] 
# NEW non-equi join with by = .EACHI (v1.9.8+)

#-------------------------------------------------------------------------46

# setting keys
kDT <- copy(DT)                       # (deep) copy DT to kDT to work with it.
setkey(kDT,x)                         # set a 1-column key. No quotes, for convenience.
setkeyv(kDT,"x")                      # same (v in setkeyv stands for vector)
v <- "x"
setkeyv(kDT,v)                        # same
haskey(kDT)                           # TRUE
key(kDT)                              # "x"


# fast *keyed* subsets
kDT["a"]                              # subset-as-join on *key* column 'x'
kDT["a", on = "x"]                    # same, being explicit using 'on=' (preferred)

# all together
kDT[!"a", sum(v), by=.EACHI]          # get sum(v) for each i != "a"

#-------------------------------------------------------------------------47
# multi-column key
setkey(kDT,x,y)                       # 2-column key
setkeyv(kDT,c("x","y"))               # same

# fast *keyed* subsets on multi-column key
kDT["a"]                              # join to 1st column of key
kDT["a", on = "x"]                    # on= is optional, but is preferred
kDT[.("a")]                           # same, .() is an alias for list()
kDT[list("a")]                        # same
kDT[.("a", 3)]                        # join to 2 columns
kDT[.("a", 3:6)]                      # join 4 rows (2 missing)
kDT[.("a", 3:6), nomatch = 0]         # remove missing
kDT[.("a", 3:6), roll = TRUE]         # locf rolling join
kDT[.("a", 3:6), roll = Inf]          # same as above
kDT[.("a", 3:6), roll = -Inf]         # nocb rolling join
kDT[!.("a")]                          # not join
kDT[!"a"]                             # same as above

#-------------------------------------------------------------------------48
# more on special symbols, see also ?"special-symbols"

DT[.N]                                # last row
DT[, .N]                              # total number of rows in DT
DT[, .N, by = x]                      # number of rows in each group
DT[, .SD, .SDcols = x:y]              # select columns 'x' and 'y'
DT[, .SD[1]]                          # first row of all columns
DT[, .SD[1], by = x]                  # first row of 'y' and 'v' for each group in 'x'
DT[, c(.N, lapply(.SD, sum)), by=x]   # get rows *and* sum columns 'v' and 'y' by group
DT[, .I[1], by = x]                   # row number in DT corresponding to each group
DT[, grp := .GRP, by = x]             # add a group counter column
X[, DT[.BY, y, on="x"], by = x]       # join within each group


# add/update/delete by reference (see ?assign)

DT[, z := 42L]                        # add new column by reference
DT[, z := NULL]                       # remove column by reference
DT["a", v := 42L, on = "x"]           # subassign to existing v column by reference
DT["b", v2 := 84L, on = "x"]          # subassign to new column by reference (NA padded)
DT[, m := mean(v), by = x][]          # add new column by reference by group
                                      # NB: postfix [] is shortcut to print()

#-------------------------------------------------------------------------49
# Data
DT = data.table(x = rep(c("b","a","c"), each=3), 
                v = c(1,1,1,2,2,1,1,2,2), 
                y = c(1,3,6), 
                a = 1:9, 
                b = 9:1)

# advanced usage
DT[, sum(v), by = .(y%%2)]          # expressions in by
DT[, sum(v), by = .(bool = y%%2)]   # same, using a named list to change by column name
DT[, .SD[2], by = x]                # get 2nd row of each group
DT[, tail(.SD,2), by = x]           # last 2 rows of each group
DT[, lapply(.SD, sum), by = x]      # sum of all (other) columns for each group
DT[, .SD[which.min(v)], by=x]       # nested query by group
DT[, list(MySum = sum(v),
          MyMin = min(v),
          MyMax = max(v)),
   by = .(x, y%%2)]                   # by 2 expressions
DT[, .(a = .(a), b = .(b)), by = x]   # list columns
DT[, .(seq = min(a):max(b)), by = x]  # j is not limited to just aggregations
DT[, sum(v), by = x][V1 < 20]         # compound query
DT[, sum(v), by = x][order(-V1)]      # ordering results
DT[, c(.N, lapply(.SD,sum)), by = x]  # get number of observations and sum per group
DT[, {tmp <- mean(y);
.(a = a - tmp, b = b - tmp)}, by = x] # anonymous lambda in 'j', j accepts any valid
                                      # expression. TO REMEMBER: every element of 
                                      # the list becomes a column in result.
pdf("new1.pdf")
DT[, plot(a, b), by = x]              # can also plot in 'j'
dev.off()
DT[, c(.(y = max(y)), lapply(.SD, min)), by = rleid(v), .SDcols = v:b]
# rleid (run length id)
#-------------------------------------------------------------------------
#-------------------------------------------------------------------------
#END