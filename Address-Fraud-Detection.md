Rules
•         Address length  Most of the orders with fake addresses are 25 characters or less
•         LTD orders Total Orders placed less than 3
•         Delivered orders  There would be zero orders either delivered, or partially delivered in the past.
•         Customer lifetime  These are typically newly registered customers : new/repeat customer
•         Email id domain  Generally are non-standard ones(eg: @ajio.com, @gm.com, @gmil.com etc.)
•         Address text patterns  Key words like “Test”, same characters repeating two times consecutively, same words repeating more than two times etc.
•         Address text patterns  Junk or monkey alphabet combinations in address fields
•         Address text patterns  Repetition of the city name once or multiple times in the address field
•         Address text patterns  10 digit mobile nos mentioned once or twice in the address fields
•         Address text patterns  e-mail ids mentioned once or twice in the address fields
•         Address text patterns  only number combinations in the address fields
•         Address text patterns  Correct and incorrect Date patterns mentioned in the address fields
•         Address text patterns  One or more only special character combinations mentioned in the address fields
We can also whitelist addresses with presence of certain keywords like Road, Sector, Main, Colony, Door, No, Number, Plot, Ground, Floor, House, Complex, Apartment, Lane, Near, Phase, Plot, Flat, Room, First/Second/Third etc)



R Codes


##############################################################################################
##                                                                                          ##
## Script Name      : Ajio_Fake_Address_Engine.R                                            ##
## Version No       : v1                                                                    ##
## Script Author    : Sayed Isa                                                             ##
## Requested by     : Adhip Wali                                                            ##
## Creation Date    : 11-Nov-2017                                                           ##
## Project Name     : Ajio_Fake_Address_Detection                                           ##
## Description      : Tagging addresses based on scores                                     ##
## Change Record    :                                                                       ##
##############################################################################################

library(data.table)
options(java.parameters = "-Xmx8024m")
library(DBI)
library(rJava)
library(RJDBC)
jdbcDriver <- JDBC(driverClass = "com.sap.db.jdbc.Driver", classPath = "/usr/sap/hdbclient/ngdbc.jar")
# jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_ANALYST" ,"Analyst$123")
jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_RUSER" ,"RRa@1234")

Sys.time()
Invalid_Domain <- dbGetQuery(jdbcConnection, "select * from RR_ANALYST.INVALID_DOMAIN_NAME")
Sys.time()

dbDisconnect(jdbcConnection)

setDT(Invalid_Domain)
Invalid_Domain <- fread('Invalid_Domain.csv')

Invalid_Domain <- unique(Invalid_Domain)
A <- data.frame(list(DOMAIN_NAME = 'gmial.co'))

Invalid_Domain <- rbind(Invalid_Domain, A)

Sys.time()
Ajio_WData <- dbGetQuery(jdbcConnection, "select * from Isa_Ajio_Order_Status_Final")
Sys.time()

setDT(Ajio_WData)

Ajio_WData[, TRANS_DATE := as.Date(TRANS_DATE)]

Ajio_WData[is.na(SHIPTO_ADDRESS_LINE1), SHIPTO_ADDRESS_LINE1 := "" ]
Ajio_WData[is.na(SHIPTO_ADDRESS_LINE2), SHIPTO_ADDRESS_LINE2 := "" ]
Ajio_WData[is.na(SHIPTO_ADDRESS_LINE3), SHIPTO_ADDRESS_LINE3 := "" ]
Ajio_WData[is.na(SHIPTO_ADDRESS_LINE4), SHIPTO_ADDRESS_LINE4 := "" ]

Ajio_WData[, ADDRESS_PREP := trimws(paste(trimws(SHIPTO_ADDRESS_LINE1, which = 'both'),
                                          trimws(SHIPTO_ADDRESS_LINE2, which = 'both'),
                                          trimws(SHIPTO_ADDRESS_LINE3, which = 'both'),
                                          trimws(SHIPTO_ADDRESS_LINE4, which = 'both'),
                                          sep = " "), which = 'right')]

names(Ajio_WData)
# 10418587
Ajio_WData <- Ajio_WData[TRANS_DATE >= '2016-05-01']
# 10409455

save(Ajio_WData, file = 'Ajio_Data_May16_Feb18.RData', compress = TRUE)

Agg_WData <- Ajio_WData[,.(MIN_DATE = min(TRANS_DATE), MAX_DATE = max(TRANS_DATE),
                           DELIVERED_QTY = sum(STATUS_FLAG),
                           ORDERS = length(unique(SHIPMENT_NO))), 
                        by = list(CUSTOMER_ID, ADDRESS_PREP)]


Agg_WData[, Length := nchar(ADDRESS_PREP)] # length of characters in address

Agg_WData[,LEN_FLAG := ifelse(nchar(ADDRESS_PREP) <= 25, 1, 0)] # 1 rule

table(Agg_WData[,.(LEN_FLAG)])

#       0       1 
# 1009903   22196

library(stringr)

Agg_WData[,DOMAIN_FLAG := ifelse(substr(CUSTOMER_ID, nchar(gsub("@.*", "", CUSTOMER_ID)) + 2,
                                        nchar(CUSTOMER_ID)) %in% Invalid_Domain$DOMAIN_NAME, 1, 0)] # 1 rule
# Validation of Domain
table(Agg_WData[,.(DOMAIN_FLAG)])

#       0       1 
# 1026785    5314

Agg_WData[, NUMBER_FLAG := ifelse(str_detect(ADDRESS_PREP, '[[:alpha:]]') & 
                                    Length == nchar(gsub('[[:punct:]]', ' ', ADDRESS_PREP)),
                                  0, 1)] # 3 subrules
# Number combination, Date Patterns in numbers and Mobile Numbers
table(Agg_WData[,.(NUMBER_FLAG)])

#       0       1 
# 1031967     132

library(stringi)

fun_vap <- function(x){
  require(stringi)
  ifelse(is.na(stri_detect_fixed(gsub("\\s+.*", "", substr(x, stri_locate_all_regex(x, '@')[[1]][1] + 1, 
                                              nchar(x))), ".")), FALSE,
         stri_detect_fixed(gsub("\\s+.*", "", substr(x, stri_locate_all_regex(x, '@')[[1]][1] + 1, 
                                                     nchar(x))), "."))
}

fun_email <- function(x){
  Flag <- unlist(lapply(x, FUN = fun_vap))
  return(Flag)
}

Sys.time()
sum(fun_email(Agg_WData[,.(ADDRESS_PREP)]), na.rm = TRUE)
Sys.time()

system.time(Agg_WData[,EMAIL_FLAG := ifelse(fun_email(Agg_WData$ADDRESS_PREP), 1, 0)]) # Email_Ids mentioned

# Agg_WData[is.na(EMAIL_FLAG), EMAIL_FLAG := 0]
# 
# Agg_WData[is.na(EMAIL_FLAG)]

table(Agg_WData[,.(EMAIL_FLAG)])

#       0       1 
# 1032010      89

fun_rep <- function(x){
  x <- gsub("[[:punct:]]", " ", tolower(x))
  words.list <- unlist(strsplit(x, "\\s+"))
  B <- length(table(words.list[nchar(words.list) >= 2])) < 
    sum(table(words.list[nchar(words.list) >= 2]))
  return(B)
}

library(parallel)
parallelCluster <- makeCluster(8)
print(parallelCluster)

clusterExport(parallelCluster, 'fun_rep')

system.time(Agg_WData[,REP_WD_FLAG := ifelse(parRapply(parallelCluster,cbind(ADDRESS_PREP),fun_rep), 1, 0)]) 
# parallel computing is better

if(!is.null(parallelCluster)) {
  parallel::stopCluster(parallelCluster)
  parallelCluster <- c()
}

table(Agg_WData$REP_WD_FLAG)
#      0      1 
# 694285 337814

fun_mob <- function(x){
  x <- gsub("[[:punct:]]"," ", tolower(x))
  A <- sum(nchar(gsub("[[:alpha:]]", "", grep("[[:digit:]]",unlist(strsplit(x," ")), value = TRUE))) > 6)
  return(A)
}

Agg_WData[,MOBILE_FLAG := ifelse(apply(cbind(ADDRESS_PREP),1,fun_mob) == 0, 0, 1)]

table(Agg_WData[,.(MOBILE_FLAG)])
#       0       1 
# 1030812    1287

fun_letterCount <- function(x) {
  A <- table(c(letters, strsplit(tolower(x), "")[[1]]))-1
  A <- A[(nrow(A) - 25) : nrow(A)]
  return(A)
}

fun_junk <- function(x){
  x <- tolower(gsub("[[:punct:]]"," ", x))
  n <- 1:length(unlist(strsplit(x, "\\s+")))
  if(dim(cbind(unlist(strsplit(x, "\\s+"))))[1] > 0){ # Contains atleast one word
    if(is.data.frame(data.frame(apply(cbind(unlist(strsplit(x, "\\s+"))), 1, fun_letterCount))[-c(1,5,9,15,21),])){ # checking whether the address contains any word
      B <- rowSums(data.frame(apply(cbind(unlist(strsplit(x, "\\s+"))), 1, fun_letterCount))[-c(1,5,9,15,21),]) # count of letters within the address
      A <- ifelse(sum(n %in% grep("[aeiou]", unlist(strsplit(x, "\\s+")))) == 0, 1,  # Presence or absence of vowels
                  ifelse(sum(colSums(data.frame(apply(cbind(unlist(strsplit(x, "\\s+"))), 1, 
                                                      fun_letterCount))[-c(1,5,9,15,21),] > 2)) > 1, 1, 
                         if(nchar(x) < 25){
                           ifelse((if(sum(B) > 0) {
                             round((sum(B[B > 2])/sum(B)),4) > 0.6499
                           } else TRUE), 1, 0)
                         } else 0))
    } else B <- sum(data.frame(apply(cbind(unlist(strsplit(x, "\\s+"))), 1, fun_letterCount))[-c(1,5,9,15,21),])
    A <- ifelse(sum(n %in% grep("[aeiou]", unlist(strsplit(x, "\\s+")))) == 0, 1,
                ifelse(sum(sum(data.frame(apply(cbind(unlist(strsplit(x, "\\s+"))), 1, 
                                                fun_letterCount))[-c(1,5,9,15,21),] > 2)) > 1, 1, 
                       if(nchar(x) < 25){
                         ifelse((if(sum(B) > 0) {
                           round((sum(B[B > 2])/sum(B)),4) > 0.6499
                         } else TRUE), 1, 0)
                       } else 0))
  } else A <- 0
  return(A)
}

parallelCluster <- makeCluster(16)
print(parallelCluster)

clusterExport(parallelCluster, 'fun_junk')
clusterExport(parallelCluster, 'fun_letterCount')

Sys.time()
system.time(Agg_WData[, JUNK_FLAG := parRapply(parallelCluster, cbind(ADDRESS_PREP), fun_junk)])

# Shutdown cluster neatly
if(!is.null(parallelCluster)) {
  parallel::stopCluster(parallelCluster)
  parallelCluster <- c()
}

table(Agg_WData[,.(JUNK_FLAG)])
#       0       1 
# 1017433   14666

fun_cnt_words <- function(x){
  x <- gsub('[[:punct:]]', ' ', tolower(x))
  A <- length(unlist(strsplit(x, "\\s+"))[nchar(unlist(strsplit(x, "\\s+"))) > 2])
  return(A)
}

Agg_WData[,':='(NO_WORDS = apply(cbind(ADDRESS_PREP), 1, fun_cnt_words))]

Agg_WData[,':='(NO_WORDS_FLAG = ifelse(NO_WORDS <= 3, 1, 0))]
table(Agg_WData[,.(NO_WORDS_FLAG)])
#       0       1 
# 1003423   28676

fun_test_word <- function(x){
  A <- sum(length(grep("test", unlist(strsplit(tolower(x), 
                                               "\\s+"))[nchar(unlist(
                                                 strsplit(tolower(x), "\\s+"))) == 4])) >= 1)
  return(A)
}

Agg_WData[, TEST_PR := apply(cbind(ADDRESS_PREP), 1, fun_test_word)]
table(Agg_WData[,.(TEST_PR)])
#       0       1 
# 1031974     125

# Final Score derived by summing the scores of each rule...

Agg_WData[, FINAL_FLAG := LEN_FLAG + DOMAIN_FLAG + NUMBER_FLAG + EMAIL_FLAG + REP_WD_FLAG + 
            MOBILE_FLAG + JUNK_FLAG + NO_WORDS_FLAG + TEST_PR]

# Tagged the Address with rules applied on address and customer_id...

Agg_WData[, TAG := ifelse(FINAL_FLAG <= 1, 'GREEN', ifelse(FINAL_FLAG >= 3, "RED", "AMBER"))]

table(Agg_WData[,.(TAG)])

Agg_WData[, DELIVERED_ORDER := ifelse(ORDERS > 0 & DELIVERED_QTY > 0, 0, 1)]

# Detecting whether the customer is repetitive or not...

LU <- function(x) {
  length(unique(x))
}

Cust_Add <- Ajio_WData[CUSTOMER_ID %in% Agg_WData$CUSTOMER_ID & ADDRESS_PREP %in% 
                         Agg_WData$ADDRESS_PREP][,.(FF = LU(TRANS_DATE)),
                                                      by = .(CUSTOMER_ID,
                                                             ADDRESS_PREP)][FF < 2, .(CUSTOMER_ID, ADDRESS_PREP)]

Agg_WData[, CUST_FLAG := ifelse(CUSTOMER_ID %in% Cust_Add$CUSTOMER_ID &
                                  ADDRESS_PREP %in% Cust_Add$ADDRESS_PREP, 'NON_REPEAT', 'REPEAT')]

# Detecting the presence of keywords in the address...

cleandata = function(sentences)
{ 
  require(tm)
  x = gsub('\\.'," ", sentences)
  x = gsub(','," ", x)
  x = gsub('-'," ", x)
  x <- gsub('[[:cntrl:]]', "", x)
  x =  gsub('\\d+','', x)
  x =  gsub('[[:punct:]]','', x)
  x = VCorpus(VectorSource(x))
  x = tm_map(x,content_transformer(tolower))# lower alphabet
  x = tm_map(x, stripWhitespace)# to remove margins and gutters
  my_stopwords <- stopwords("english")[-c(65,126:134)]
  x = tm_map(x, removeWords, my_stopwords)
  x = tm_map(x, removePunctuation)
  x <- tm_map(x, PlainTextDocument)
  x <-data.frame(text = unlist(sapply(x, `[`, "content")), stringsAsFactors=F)
  return(x)
}

detectCores()
Sys.time()
parallelCluster <- makeCluster(8)
print(parallelCluster)

clusterExport(parallelCluster, 'cleandata')

system.time(
  tm_data <- parRapply(parallelCluster, cbind(Agg_WData[,.(ADDRESS_PREP)]), cleandata)
)
#   user  system elapsed 
# 80.652   3.638 207.729  

# After upgradation
#  user  system elapsed 
# 5.384   0.691 354.723 

if(!is.null(parallelCluster)) {
  parallel::stopCluster(parallelCluster)
  parallelCluster <- c()
}

tm_data <- data.table(t(data.frame(tm_data)))
# setDT(tm_data)
class(tm_data)
names(tm_data)
setnames(tm_data, names(tm_data)[1], "ADDRESS_PREP")
class(tm_data[,.(ADDRESS_PREP)])

###################  calculate score for address ###############

# scoring evaluation function
score.sentiment <- function(sentence, valid_address, state_district_name,
                            taluka_name, .progress='none')
{
  require(plyr)
  require(stringr)
  scores <- laply(sentence, function(sentence, valid_address, state_district_name,
                                     taluka_name)
  {
    A <- sentence
    sentence <- gsub('[[:punct:]]', " ", sentence)
    sentence <- gsub('[[:cntrl:]]', " ", sentence)
    sentence <- gsub('\\d+',' ', sentence)
    sentence <- trimws(tolower(sentence), which = 'both')
    
    word.list <- strsplit(sentence, '\\s+')
    words <- unlist(word.list)
    
    valid_address.matches = match(words,valid_address)
    state_district.matches = match(words,state_district_name)
    taluka.matches = match(words,taluka_name)
    
    valid_address.matches = !is.na(valid_address.matches)
    state_district.matches = !is.na(state_district.matches)
    taluka.matches = !is.na(taluka.matches)
    
    score <- sum(valid_address.matches) + sum(state_district.matches) + sum(taluka.matches)
    
    score <- ifelse(nchar(sentence) < 15,  length(unlist(strsplit(A, " "))) - 15, score)
    
    return(score)
  }, valid_address, state_district_name, taluka_name, .progress=.progress)
  scores.df <- data.frame(score=scores, text=sentence)
  return(scores.df)
}


valid_address = scan('Valid Address words.txt',what='character',comment.char=';',sep = "\n")
state_district_name = scan('State and district dict.txt',what='character',comment.char=';',sep = "\n")
taluka_name = scan('taluka dict.txt', what='character', comment.char=';',sep = "\n") #positive word dictionary

scores <- score.sentiment(Agg_WData$ADDRESS_PREP,valid_address, state_district_name, taluka_name, 
                          .progress = 'text')
#View(scores)
class(scores)   #[1] "data.frame"
names(scores)  #[1] "score" "text" 
summary(scores$score)

table(scores$score)

classifyword = mutate(scores, FLAG=ifelse(scores$score >= 0, 'Genuine', ifelse(scores$score >= -5, 
                                                                               'Amber', 'Fake')))

round(prop.table(table(classifyword$FLAG)), 6)

Agg_WData = cbind(Agg_WData, classifyword[,c(1,3)])

# Finalised one...
Agg_WData[, FINAL_TAG := ifelse(TAG == 'GREEN' & DELIVERED_ORDER == 0,
                                'GREEN', ifelse(TAG == 'RED',
                                                'RED', ifelse(TAG != 'GREEN' & DELIVERED_QTY <= 1 & 
                                                                CUST_FLAG == 'NON_REPEAT' & 
                                                                score < 0, 'RED',
                                                              ifelse((TAG == 'GREEN' |
                                                                        DELIVERED_QTY > 0) &
                                                                       score >= 0,
                                                                     'GREEN', 'AMBER'))))]

round(prop.table(table(Agg_WData[, .(FINAL_TAG)])), 3)

table(Agg_WData[, .(FINAL_TAG)])

