source("Modified_functions.R")
# -----------------------------------------------------------------
# Data Preparation

library(DBI)
library(ROracle)
library(arules)
Sys.setenv("ORACLE_HOME" = "/oracle/app/oracle/product/12.1.0/client_1") # for server 114
drv <- dbDriver("Oracle")
con <- dbConnect(drv, username = "datemp", password = "prd_temp$08#", dbname = "odsprod")  # for Prod

# Trends_Data_1015_0417 - this is from backup

# elog <- Trends_Data_1015_0417[nchar(MOBILE_CARD) == 10,list(cust = MOBILE_CARD,
#                                     date = TRANS_DATE, 
#                                     sales = GROSS_AMT + DISCOUNT_AMT),]

# ----------------------------------------------------------------------------------------
# merging data to unique customer_no & trans_date
# elog2 <- elog[,list(sales = sum(sales)), by = list(cust, date)]

# --------------------------------------------------------------------------------------
x <- as.Date("2017-04-30") + 1 
Trends_RF <- elog2[, list(RECENCY = round(as.numeric(x - max(date))/7,2),
                          FREQUENCY = length(unique(date))), by = cust]

Trends_RF_Single_custs <- Trends_RF[FREQUENCY == 1 & RECENCY > 27]$cust
Trends_RF_Single <- Trends_RF[!cust %in% Trends_RF_Single_custs]$cust
Trends_RF_Data_1timers_6m <- elog2[cust %in% Trends_RF_Single]
#-------------------------------------------------
Trends_RF_filter <- Trends_RF_Data_1timers_6m[, list(RECENCY = round(as.numeric(x - max(date))/7,2),
                                                     FREQUENCY = length(unique(date))), by = cust]
Trends_RF_Single_custs <- Trends_RF_filter[FREQUENCY > 19]$cust
Trends_RF_Single <- Trends_RF_filter[!cust %in% Trends_RF_Single_custs]$cust
Trends_RF_Data_1timers_6m <- Trends_RF_Data_1timers_6m[cust %in% Trends_RF_Single]
#---------------------------------------------------------------------------------------

# Calibration Period

end.of.cal.period <- as.Date("2016-07-31")
# elog.cal <- Trends_RF_Data_1timers_6m[date >= as.Date("2016-05-01") & date <= end.of.cal.period]
elog.cal <- Trends_RF_Data_1timers_6m[date <= end.of.cal.period]
elog.cal <- data.table(elog.cal)
dim(elog.cal)
#  8007820  
#  7769696       

# -----------------------------------------------------------------
min_max_date <- elog.cal[,list(birth.per = min(date),
                               last.date = max(date),
                               x = length(unique(date)) - 1),by = cust]
min_max_date[,':='(t.x = round(as.numeric(last.date - birth.per)/7,2),
                    T.cal = round(as.numeric(end.of.cal.period - birth.per)/7,2)),]

cal.cbs <- min_max_date[,list(cust, x, t.x, T.cal),]
cal.cbs1 <- data.frame(cal.cbs)
cal.cbs <- data.frame(cal.cbs)
# cal.cbs_without_filters <- cal.cbs1
#---------------------------Outliers----------------------------------

# sort(cal.cbs$x, decreasing = T)[1:50]

# cal.cbs$x[cal.cbs$x > 50] <- 50

# -----------------------------------------------------------------
# Parameter Estimation
cal.cbs$cust <- NULL
proc <- proc.time()
params <- bgnbd.EstimateParameters(cal.cbs); # 1min
proc.time() - proc
#  1.9176498 20.9285781  0.5838434  1.6409688
# 2.2469879 25.8478759  0.6567209  1.8841040

system.time(
LL <- bgnbd.cbs.LL(params, cal.cbs));
# -21937041
# -----------------------------------------------------------------

proc <- proc.time()
p.matrix <- c(params, LL);
for (i in 1:2) {
  params <- bgnbd.EstimateParameters(cal.cbs, params);
  LL <- bgnbd.cbs.LL(params, cal.cbs);
  p.matrix.row <- c(params, LL);
  p.matrix <- rbind(p.matrix, p.matrix.row);
}
proc.time() - proc
colnames(p.matrix) <- c("r", "alpha", "a", "b", "LL");
rownames(p.matrix) <- 1:3;
p.matrix;
# r    alpha        a        b       LL
# 1.917650 20.92858 0.5838434 1.640969 -19058257

bgnbd.PlotTransactionRateHeterogeneity(params)

bgnbd.PlotDropoutRateHeterogeneity(params)

# -----------------------------------------------------------------
# Individual Level Estimations

bgnbd.Expectation(params, t = 13);
# 2.111473
## [1] 7.750129 t = 52
## [1] 3.913195 t = 26

# -----------------------------------------------------------------
cal.cbs["77",]
# x t.x T.cal
# 77 15  37 51.29
x <- cal.cbs["77", "x"]
t.x <- cal.cbs["77", "t.x"]
T.cal <- cal.cbs["77", "T.cal"]
bgnbd.ConditionalExpectedTransactions(params, T.star = 13,
                                      x, t.x, T.cal)
# [1] 3.357939

hd <- cal.cbs
hd1 <- bgnbd.PAlive(params, hd$x, hd$t.x, hd$T.cal)
# [1] 0.8174254
cal.cbs1$p.Alive <- round(hd1,2)
cal.cbs1$p.Churn <- round(1 - hd1, 2)
rm(hd,hd1)
# -----------------------------------------------------------------
for (i in seq(1, 10, 1)) {
  cond.expectation <- bgnbd.ConditionalExpectedTransactions(
    params, T.star = 13, x = i,
    t.x = 10, T.cal = 22)
  cat("x:",i,"\t Expectation:",cond.expectation, fill = TRUE)
}
## SL
# x: 10 	 Expectation: 4.513634
# x: 15 	 Expectation: 5.917724
# x: 20 	 Expectation: 6.589581
# x: 25 	 Expectation: 6.007106

# -----------------------------------------------------------------
# Plotting/ Goodness-of-fit
bgnbd.PlotFrequencyInCalibration_optim(params, cal.cbs, 7)

# Expected Transactions given the past purchase history and period to forecast
cal.cbs1$Exp_Trns_Hold <- round(bgnbd.ConditionalExpectedTransactions(params, T.star = 36, cal.cbs$x,
                                      cal.cbs$t.x,cal.cbs$T.cal),6)
 
# Expected_BG <- bgnbd.ConditionalExpectedTransactions(params, T.star = 26, cal.cbs$x,
#                                                      cal.cbs$t.x,cal.cbs$T.cal)
head(cal.cbs_without_filters)
# cal.cbs1$Expected_Trns_out <- Expected_BG - cal.cbs1$Expected_Trns_Hold
# -----------------------------------------------------------------

elog2_tot_cust_trans <- Trends_RF_Data_1timers_6m[,list(tot.cust.trans = length(unique(date))), by = cust]
elog2_tot_cust_trans <- data.frame(elog2_tot_cust_trans)
cal.cbs.star <- plyr::join(cal.cbs1, elog2_tot_cust_trans)
cal.cbs.star$x.star <- cal.cbs.star$tot.cust.trans - cal.cbs1$x - 1     # removing first transaction
cal.cbs$x.star <- cal.cbs.star$x.star
cal.cbs1$Actual_hold <- cal.cbs.star$x.star
# x   t.x T.cal x.star
# 1 3 50.14 52.14      1
# 2 2 47.29 52.14      1
# 3 2 41.00 52.14      1

# -----------------------------------------------------------------

T.star <- 39 # length of the holdout period
censor <- 7 # This censor serves the same purpose described above
x.star <- cal.cbs[,"x.star"]
bgnbd.PlotFreqVsConditionalExpectedFrequency(params, T.star,
                                                     cal.cbs[,-4], x.star, censor)
bgnbd.PlotRecVsConditionalExpectedFrequency(params, cal.cbs[,-4], T.star, x.star)

# -----------------------------------------------------------------
# daily and weekly number of customers 
d.track.date <- Trends_RF_Data_1timers_6m[, list(d.track.data = length(unique(cust))), by = date]
d.track.date$week <- fun.week.day(d.track.date$date)
w.track.data.week <- d.track.date[,list(w.track.data = sum(d.track.data)), by = week][order(week)]
w.track.data <- as.numeric(w.track.data.week$w.track.data)

# -----------------------------------------------------------------

T.cal <- cal.cbs[,"T.cal"]
T.tot <- 83
# n.periods.final <- 83
proc <- proc.time()
inc.tracking <- bgnbd.PlotTrackingInc(params, T.cal,
                                      T.tot, w.track.data)
proc.time() - proc
inc.tracking[,20:25]
write.csv(inc.tracking, "inctracking.csv")
# -----------------------------------------------------------------

cum.tracking.data <- cumsum(w.track.data)
cum.tracking <- bgnbd.PlotTrackingCum(params, T.cal,
                                      T.tot, cum.tracking.data)
cum.tracking[,20:25]
write.csv(cum.tracking, "cumtracking.csv")
# -----------------------------------------------------------------

# predicted frequencies given the past history

tbl_t.cal <- as.data.frame(table(cal.cbs[,"T.cal"]))
tbl_t.cal$Var1 <- as.numeric(as(tbl_t.cal$Var1, "character"))
names(tbl_t.cal)[1] <- "T.cal"
cal.cbs <- as.data.frame(cal.cbs)
tbl_t.cal$T.cal <- as.numeric(substr(sort(unique(tbl_t.cal$T.cal)),1,8))
cal.cbs$T.cal <- as.numeric(substr((cal.cbs$T.cal),1,8))
cal.cbs2 <- plyr::join(cal.cbs, tbl_t.cal)

x_hat <- mapply(bgnbd.pmf_optim,cal.cbs2$x,cal.cbs2$T.cal) * cal.cbs2$Freq
fun.Model.Accuracy(cal.cbs$x.star, cal.cbs1$Expected_Trans)

fun.Model.Accuracy(cal_Sample_cust$Actual_out, cal_Sample_cust$Expected_Trns_out)

predictions = cut(probabilities,c(-Inf,0.6,Inf),labels = c(0,1)) 
library(caret)
confusionMatrix(train$STATUS,predictions)

fun.Model.Accuracy(cal.cbs1$Actual_hold, cal.cbs1$Exp_Trns_Hold)
cal.cbs1$Exp_Hold_rnd <- round(cal.cbs1$Exp_Trns_Hold)

table(cal.cbs1$Actual_hold, cal.cbs1$Exp_Hold_rnd)
#-----------------------------------------------------------------------------------------------------

# removing churn customers for prediction of expected frequencies

cal.cbs2 <- cal.cbs1[cal.cbs1$p.Churn < 0.45,]
cal.cbs2$Exp_Trns_Hold <- round(bgnbd.ConditionalExpectedTransactions(params, T.star = 26, cal.cbs2$x,
                                                                      cal.cbs2$t.x,cal.cbs2$T.cal),6)
cal.cbs2$Exp_Hold_rnd <- round(cal.cbs2$Exp_Trns_Hold)

fun.Model.Accuracy(cal.cbs2$Actual_hold, cal.cbs2$Exp_Trns_Hold)

table(cal.cbs2$Actual_hold, cal.cbs2$Exp_Hold_rnd)
#-------------------------------------------------
cal.cbs3 <- cal.cbs1[cal.cbs1$p.Churn >= 0.5,]
cal.cbs3$Exp_Trns_Hold <- round(bgnbd.ConditionalExpectedTransactions(params, T.star = 26, cal.cbs3$x,
                                                                      cal.cbs3$t.x,cal.cbs3$T.cal),6)
cal.cbs3$Exp_Hold_rnd <- round(cal.cbs3$Exp_Trns_Hold)

fun.Model.Accuracy(cal.cbs1$Actual_hold, cal.cbs1$Exp_Trns_Hold)

table(cal.cbs2$p.Churn < 45)

HLgof.test(cal.cbs1$p.Churn, cal.cbs1$Actual_hold,ngr = 4)

#---------------------------------------------------------------------
Data_For_Bhushan <- cal.cbs1[,.(cust,p.Churn,Actual_hold)]
Data_For_Bhushan$Predict_Churn[Data_For_Bhushan$p.Churn < 0.45] <- 0
Data_For_Bhushan$Predict_Churn[Data_For_Bhushan$p.Churn >= 0.45] <- 1

Data_For_Bhushan$Actual_Churn[Data_For_Bhushan$Actual_hold == 0] <- 1
Data_For_Bhushan$Actual_Churn[Data_For_Bhushan$Actual_hold >= 1] <- 0

Data_For_Bhushan$Actual_hold <- NULL

Data_Backup <- cal.cbs1

dim(cal.cbs1[cal.cbs1$p.Churn < 0.45 & cal.cbs1$Actual_hold > 0,])
