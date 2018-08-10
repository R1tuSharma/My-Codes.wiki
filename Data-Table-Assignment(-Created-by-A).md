library('plyr')

#ANS 1 Aggregate the data by taking lowest value of ‘year’ with respect to ‘ID’
baseball
a <- aggregate(id~year,baseball,min)
names(baseball)
# 1 
right_join <- merge(baseball,a,by="id",baseball.all=TRUE )
#2 Right join on baseball data
ryt_join= join(baseball,a,by="id",type="right")
#3
library('data.table')
x <- data.table(baseball,key = "id")
y<- data.table(a,key = "id")
rite_join <- merge(x,y,by="id",type="right") 
2
dim(baseball)
dim(a)
dim(right_join)
dim(ryt_join)
dim(rite_join)

#part3
system.time(right_join)
system.time(ryt_join)
system.time(rite_join)

########## ANS 2 ###############

age=c('0-15','16-29','30-44','45-64','65+')
sex <- c('male','female')
country <- c('England','Wales','Scotland','N.Ireland')
health <- c('poor','average','good')
age=sample(age,200,replace=TRUE)
sex=sample(sex,200,replace=TRUE)
country=sample(country,200,replace=TRUE)
health=sample(health,200,replace=TRUE)

survey <-data.frame(age,sex,country,health,stringsasfactors=FALSE)
head(survey)
install.packages('descr')
library('descr')
# a)
prop.table(table(survey[,1:2]),1
prop.table(table(survey[,1:2]),2)
table(survey$age,survey$sex)
# b)
table1= table(Age=survey$age,Sex=survey$sex,Health=survey$health) 
ftable(prop.table(addmargins(table1))*100)
prop.table(ftable(addmargins(table1)))*100

#ANS3

  alpha=data.frame(col1=letters[seq(1,26)],col2=sort((rep(alpha$col1[1:13],each=2)),decreasing=TRUE) )

#1 If letters ‘M’ and ‘L’ are present in col2 then extract its corresponding elements from col1
alpha[which(alpha$col2=="m" | alpha$col2 == "l" ),]

 
#2 
alpha$col3=rep(c(1:4),times=c(6,10,4,6))
alpha[which(alpha$col2=="m" | alpha$col2 == "l" ),1]=NA
colSums(is.na(alpha))
rowSums(is.na(alpha))
alpha

#3
alpha[is.na(alpha)]='z'
head(alpha)
str(alpha)

#4 Extract rows from above data for which M’ and ‘L’ are present in column col2.
alpha[which(alpha$col2=="m"|alpha$col2=="l"),]

#5Take a vector x <- c(1:5, 3:8) and find repeated elements in it
x <- c(1:5, 3:8)
table(x)

#ANS4
Employee=data.frame(subject="John",time=1,age=33,weight=90,height=2,stringsAsFactors=FALSE)
Employee=rbind(Employee,c("Mary",1,NA,NA,2))

#1
table2=melt(Employee,id=c("subject","time"),na.rm=TRUE)
table2

#2
install.packages("reshape2")
dcast(table2, formula = time+subject  ~ variable)

#Ans5
x=c(1:50)
Report=function(x){
  summary=print(summary(x))
  iqr=print(IQR(x, na.rm = FALSE))
  range=print(range(x))
}
Report(x)

#Ans6
iris
install.packages("data.table")
library('data.table')
data1= as.data.table("iris")
#1
data1[Sepal.Length<6 & (Species=='setosa'|Species=='virginica'),,]

#2
aggregate(iris,by=list(iris$Species),mean,na.rm=TRUE)
aggregate(iris,by=list(iris$Species),var,na.rm=TRUE)

#3
x=data.table(a=LETTERS[c(3L,1:3)],b=c(4:7))
#4
x$c=c(8)
#5
ifelse(x$b>4,x$d=c*2,16)
#6
x$e=data.frame(aggregate(x$d,by=list(category=x$a),sum))
#or
tapply(x$d,x$a,sum)
#7
data2=data.table(A=rep(1:3,each=4),B=rep(1:4,each=3),C=rep(1:2,6))
data2[duplicated(data2),]
unique(data2)
#8
data2$D=rep(c("TEA","COFFEE"),6)
data.table(data2)[ grep("TE", D) ]
#9
DT = data.table(x=c(1,NaN,NA,3),y=c(NA_integer_, 1:3),z=c("a",NA_character_,"b","c"))
library(dplyr)
filter(DT,!is.na(DT[,2:3]))#not correct
DT[complete.cases(DT),]
#10
na.omit(DT)

#Ans7
library('lubridate')
X1 <- c("May 11, 1996", "September 12, 2001", "July 1, 1988",tz=NULL)
X2 <- c("7/8/97","10/23/02","1/4/91",tz=NULL)
X1
X2
class(X1)
class(X2)

#tz might cause problem
#1
typeof(X1)
typeof(X2)
X1=mdy(X1)
X2=mdy(X2)
class(X1)
class(X2)

X2=as.Date(X2)
#2
X1=as.POSIXct(X1) #define X,mdy,as.Date,day()=.....
month(X1)=12
X1
day(X2)=24
X2
as.Date(X2)

#3
X3 <- c ("May 11, 1996 12:05", "September 12, 2001 1:00", "July 1, 1988 3:32")
X4 <- c("7/8/97 8:00","10/23/02: 12:00","1/4/91 2:05")
class(X3)
X3=mdy_hm(X3)
as.Date(X3)
hour(X3)
minute(X3)
X4=mdy_hm(X4,tz="US")
as.Date(X4)
hour(X4)
minute(X4)

        q()     
        




