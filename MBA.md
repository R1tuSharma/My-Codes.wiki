#########################################################################
##                                                                     ##
##            Script Name        : MBA_Value_WB_May2018.R              ##
##            Version No         : V1                                  ##
##            Script Author      : Ritu Sharma                         ##
##            Requested By       : Pallavi Gurjar                      ##
##            Creation Date      : 15-May-2018                         ##
##            Project Name       : Association Analysis                ##
##            Description        : Objective is to do Association      ##
##                                  Analysis on value data             ##
##                                                                     ##
##           Data Analysis Period: 15-Nov-2017 to 14-May-2018          ##
##                                                                     ##
##                                                                     ##
##    Second Iteration done excluding following bricks on same data    ##
##                 # 10 <- FRESH FRUITS & VEGATABLES                   ##   
##                 # 14 <- DIARY                                       ##
##                 # 75 <- CONCESSIONAIRE SERVICES                     ##
##                 # 99 <- CONSUMABLES                                 ##  
##                                                                     ##
#########################################################################


## Establishing Connection with HANA and Reading data to be used for Analysis

options(java.parameters = "-Xmx8024m")
library(DBI)
library(rJava)
library(RJDBC)
jdbcDriver <- JDBC(driverClass = "com.sap.db.jdbc.Driver", classPath = "/usr/sap/hdbclient/ngdbc.jar")
# jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_ANALYST" ,"Analyst$123")
jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_RUSER" ,"RRa@1234")

Sys.time()
Value_WB_data <- dbGetQuery(jdbcConnection,  "select * from ISA_VALUE_MBA_FINAL where REGION = 'WB';")   ### dim - 5470693  19
Sys.time()

head(Smart_data)
max(substr(Smart_data$TKT,1,10))

# Data Backup
save(Value_WB_data,file = "Value_WB_15Nov2017_14May2018.RData",compress = TRUE)


########## MBA 

library(data.table)
setDT(Value_WB_data)

fun_len_uni <- function(x) {
  length(unique(x)) 
}
# ===================================================================================



# COLUMN OF BRAND-BRICK =============================================================
Value_WB_data[, `:=`(BRAND_BRICK = paste(BRAND_ID_DESC,LEVEL5_DESC, sep = " | "),
             BRAND_BRICK_ID = paste(BRAND_ID,LEVEL5, sep = " | "))]
head(Value_WB_data)
# ===================================================================================


# CHECKING FOR NA's
apply(Value_WB_data,2, function(X)sum(is.na(X))) # BRAND_ID_DESC has NA's # 25894 NA's
# ===================================================================================


# REMOVING NA's FROM Data
Value_WB_data <- Value_WB_data[!is.na(BRAND_ID_DESC)] # 5444799
# ===================================================================================

# # # # # # # # # # # # # # # # # # # # # # #     BRICK           # # # # # # # # # # # # # # # # # # # # # # # # # # # # # # # # # # #

# CONSIDERING ONLY THOSE TICKETS WHO HAVE MORE THAN ONE ARTICLE IN THE BASKET

# 
X <-Value_WB_data[, .(CNT = fun_len_uni(LEVEL5)),by = .(TKT)][
  order(CNT, decreasing = TRUE)][CNT > 1] # TICKETS WITH >1 ARTICLE IN BASKET

Value_WB_data_Brk <- Value_WB_data[TKT %in% X$TKT] # 5067145

# ===================================================================================


# TAKING ONLY REQUIRED COLUMN FOR FURTHER ANALYSIS ==================================

## Brick
Tran_11 <- Value_WB_data_Brk[,.(Item = unique(LEVEL5_DESC)),by = .(TKT)] # 5089541       2
dim(Tran_11) # 


# ===================================================================================

# SPLITTING THE DATA & CONVERTING IT INTO TRANSACTION (CREATING BASKET FOR EACH TICKET)
#Brick
Agg_Data11 <- split(Tran_11$Item, Tran_11$TKT)
txns11 <- as(Agg_Data11, "transactions")
inspect(head(txns11))
# ===================================================================================


# RULES GENERATION ==================================================================
library(arules)
Sys.time()
basket_rules <- apriori(txns11, parameter = list(supp = 0.002, conf = 0.90 , target = "rules"),
                        appearance = list(default = 'both'))
Sys.time()
# ===================================================================================
summary(basket_rules)
# Considering only non-redundant rules
inspect(basket_rules[!is.redundant(basket_rules)])
DF_basket_rules <- as(basket_rules[!is.redundant(basket_rules)],"data.frame")
setDT(DF_basket_rules)
write.csv(DF_basket_rules,"DF_basket_rules.csv", row.names = FALSE)

# CONTROLLING RHS ========================================================================
#X <- "LAUNDRY DETERGENTS"
#X <- "CHOCOLATES"
#X<-"PERSONAL WASH"
#X<-"MUSTARD OIL"
X<- "COOKIES"


Sup <- 0.0003
Conf <- 0.6

basket_rules <- apriori(txns11, parameter = list(supp = Sup, conf = Conf, target = "rules",maxlen = 4),
                        appearance = list(rhs = X ,default = 'lhs'))


inspect(basket_rules[!is.redundant(basket_rules)])

