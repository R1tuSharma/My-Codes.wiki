##############################################################################################
##                                                                                          ##
## Script Name      : AJIO_Ad_Analyis                                                       ##
## Version No       : v1.1                                                                  ##
## Script Author    : Samadhan Gaikwad                                                      ##
## Requested by     : Adhip Wali                                                            ##
## Creation Date    : 13-Mar-2017                                                           ##
## Project Name     : AJIO Ad Expenditure Analysis                                          ##
## Description      :                                                                       ##
## Change Record    :                                                                       ##
##                                                                                          ##
##############################################################################################

library(DBI)
library(ROracle)
library(arules)
#Sys.setenv("ORACLE_HOME" = "/data2/app/oracle/product/11.2.0/client_1") # for Server 156
Sys.setenv("ORACLE_HOME" = "/oracle/app/oracle/product/12.1.0/client_1") # for server 114
drv <- dbDriver("Oracle")
con <- dbConnect(drv, username = "datemp", password = "prd_temp$08#", dbname = "odsprod")  # for Prod
# con1 <- dbConnect(drv, username = "datemp", password = "DATEMP", dbname = "odsprod2")  # for Prod2

unpaid_traffic <- dbGetQuery(con, "select * from vini_ga_unpaid_traffic")        #30390
mktg_exp_overall <- dbGetQuery(con, "select * from vini_mktg_exp_overall")        #31739
ga_header <- dbGetQuery(con, "select * from Vini_fnl_ga_header") 
market_cost <- dbGetQuery(con, "select * from TD_VINI_MARKET_COST")
# mv_sales_stock <- dbGetQuery(con, "select * from VINNIE_MV_SALES_STOCK") 
X <- cor(scale(mktg_exp_overall[mktg_exp_overall$CHANNEL_1 %in% c("Facebook_Overall_jan",
                                                                  "Facebook_Overall_mar",
                                                                  'Google_Overall_jan',
                                                                  'Google_Overall_mar'),-(1:2)]))
write.csv(X,"X.csv")

X <- cor(scale(mktg_exp_overall[!mktg_exp_overall$CHANNEL_1 %in% c("Facebook_Overall_jan",
                                                                  "Facebook_Overall_mar",
                                                                  'Google_Overall_jan',
                                                                  'Google_Overall_mar'),-(1:2)]))
write.csv(X,"X.csv")

#---------------------------------------------------------------------------------------------------
daily_revenue <- read.csv("DayWise_GrossRevenue.csv")
daily_revenue$ORDER_DATE <- as(daily_revenue$ORDER_DATE, 'character')
daily_revenue$ORDER_DATE <- as.Date(daily_revenue$ORDER_DATE, format = '%d-%m-%Y')
unpaid_traffic$CALENDER_DATE <- as.Date(unpaid_traffic$CALENDER_DATE)
names(daily_revenue) <- c("CALENDER_DATE", "GROSS_REVENUE", "APP_REVENUE", "WEB_REVENUE")


mktg_exp_overall$CHANNELS <- gsub(x = toupper(mktg_exp_overall$CHANNEL_1),pattern = "_MAR", replacement = "")
mktg_exp_overall$CHANNELS <- gsub(x = toupper(mktg_exp_overall$CHANNELS),pattern = "_JAN", replacement = "")
library(data.table)
mktg_exp_overall <- data.table(mktg_exp_overall)
mktg_exp_overall_agg <- mktg_exp_overall[,list(IMPRESSIONS = sum(IMPRESSIONS),
                                               CLICKS = sum(CLICKS),
                                               COST = sum(COST),
                                               SESSIONS = sum(SESSIONS),
                                               TRANSACTIONS = sum(TRANSACTIONS),
                                               REVENUE = sum(REVENUE), 
                                               INSTALL = sum(INSTALL)),
                                         by = list(CALENDER_DATE, CHANNELS)]
mktg_exp_overall_agg$CPC <- mktg_exp_overall_agg$COST / mktg_exp_overall_agg$CLICKS
mktg_exp_overall_agg$CPC[is.nan(mktg_exp_overall_agg$CPC)] <- 0 
mktg_exp_overall_agg$CPT <- mktg_exp_overall_agg$COST / mktg_exp_overall_agg$TRANSACTIONS
mktg_exp_overall_agg$CPT[is.nan(mktg_exp_overall_agg$CPT)] <- 0
mktg_exp_overall_agg$ROAS <- mktg_exp_overall_agg$REVENUE / mktg_exp_overall_agg$COST
mktg_exp_overall_agg$ROAS[is.nan(mktg_exp_overall_agg$ROAS)] <- 0 
mktg_exp_overall_agg$CTR <- mktg_exp_overall_agg$CLICKS / mktg_exp_overall_agg$IMPRESSIONS
mktg_exp_overall_agg$CTR[is.nan(mktg_exp_overall_agg$CTR)] <- 0
mktg_exp_overall_agg$CONVERSION <- mktg_exp_overall_agg$TRANSACTIONS / mktg_exp_overall_agg$SESSIONS
#-------------------------------------------------------------------------------------------------------------------
fun_app_overall <- function(x, type){
  x[x == type] <- 1L
  x[x != '1'] <- 0L
  x <- as.numeric(x)
  return(x)
}

mktg_exp_overall_agg$APP_OVERALL <- fun_app_overall(mktg_exp_overall_agg$CHANNELS, "APP_OVERALL")
mktg_exp_overall_agg$WEB_OVERALL <- fun_app_overall(mktg_exp_overall_agg$CHANNELS, "WEB_OVERALL")
mktg_exp_overall_agg$GOOGLE_OVERALL <- fun_app_overall(mktg_exp_overall_agg$CHANNELS, "GOOGLE_OVERALL")
mktg_exp_overall_agg$FACEBOOK_OVERALL <- fun_app_overall(mktg_exp_overall_agg$CHANNELS,"FACEBOOK_OVERALL")

mktg_exp_all_agg_app_web <- mktg_exp_overall_agg[CHANNELS %in% c("APP_OVERALL","WEB_OVERALL")]
mktg_exp_all_agg_gle_fb <- mktg_exp_overall_agg[CHANNELS %in% c("GOOGLE_OVERALL","FACEBOOK_OVERALL")]

tot_revenue_paid <- mktg_exp_all_agg_app_web[,list(PAID_REVENUE = sum(REVENUE)), by = CALENDER_DATE]

tot_revenue_paid$CALENDER_DATE <- as.Date(tot_revenue_paid$CALENDER_DATE)
# revenue_unpaid <- data.frame(revenue_unpaid)
tot_revenue_paid <- data.frame(tot_revenue_paid)
daily_revenue$CALENDER_DATE <- as(daily_revenue$CALENDER_DATE, 'character')
tot_revenue_paid$CALENDER_DATE <- as(tot_revenue_paid$CALENDER_DATE, 'character')
revenue_unpaid <- plyr::join(tot_revenue_paid,daily_revenue)
revenue_unpaid$UNPAID_REVENUE <- revenue_unpaid$GROSS_REVENUE - revenue_unpaid$PAID_REVENUE
revenue_unpaid_1 <- revenue_unpaid[,c("CALENDER_DATE","UNPAID_REVENUE")]

unpaid_traffic$CALENDER_DATE <- as(unpaid_traffic$CALENDER_DATE, 'character')
unpaid_traffic_revenue <- plyr::join(unpaid_traffic, revenue_unpaid_1)
#----------------------------------------------------------------------------------------------------------------
mktg_exp_all_agg_app_web <- data.frame(mktg_exp_all_agg_app_web)
mktg_exp_all_agg_gle_fb <- data.frame(mktg_exp_all_agg_gle_fb)

X <- cor(scale(mktg_exp_all_agg_gle_fb[mktg_exp_all_agg_gle_fb$CHANNELS == 'GOOGLE_OVERALL',-(1:2)]))
X <- cor(scale(mktg_exp_all_agg_gle_fb[mktg_exp_all_agg_gle_fb$CHANNELS == 'FACEBOOK_OVERALL',-(1:2)]))
X <- cor(scale(mktg_exp_all_agg_app_web[mktg_exp_all_agg_app_web$CHANNELS == 'APP_OVERALL',-(1:2)]))
X <- cor(scale(mktg_exp_all_agg_app_web[mktg_exp_all_agg_app_web$CHANNELS == 'WEB_OVERALL',-(1:2)]))
write.csv(X,"X.csv")

#-----------------------------------------------------------------------------------------------------

transpose_data <- mktg_exp_all_agg_gle_fb[,c("CALENDER_DATE","CHANNELS","IMPRESSIONS", "CLICKS", "COST","REVENUE","SESSIONS","TRANSACTIONS", "INSTALL")]
X <- mktg_exp_all_agg_gle_fb[,c("CHANNELS","COST","CALENDER_DATE")]
transpose_Date_reshape <- reshape(X, v.names = "COST", timevar = "CHANNELS", idvar = "CALENDER_DATE",direction = 'wide')
names(transpose_Date_reshape) <- gsub("COST.", "", names(transpose_Date_reshape),fixed = TRUE)
transpose_Date_reshape[is.na(transpose_Date_reshape)] <- 0L
library(data.table)
transpose_data <- data.table(transpose_data)
transpose_data_agg <- transpose_data[,list(TOT_REVENUE = sum(REVENUE),
                                           TOT_SESSIONS = sum(SESSIONS),
                                           TOT_TRANSACTIONS = sum(TRANSACTIONS),
                                           TOT_CLICKS = sum(CLICKS),
                                           TOT_IMPRESSIONS = sum(IMPRESSIONS),
                                           TOT_INSTALL = sum(INSTALL)), by = CALENDER_DATE]
transpose_data_agg <- data.frame(transpose_data_agg)
final_trans_gl_fb_data <- plyr::join(transpose_Date_reshape, transpose_data_agg)
final_trans_gl_fb_data <- final_trans_gl_fb_data[order(final_trans_gl_fb_data$CALENDER_DATE),]
# final_trans_gl_fb_data$CONVERSIONS <- final_trans_gl_fb_data$TOT_TRANSACTIONS / final_trans_gl_fb_data$TOT_SESSIONS
X <- cor(scale(final_trans_gl_fb_data[,-1]))
write.csv(X,"X.csv")

lm_fb_gl <- lm(TOT_SESSIONS ~ FACEBOOK_OVERALL + GOOGLE_OVERALL, data = final_trans_gl_fb_data)
summary(lm_fb_gl)
summary(lm(TOT_REVENUE ~ FACEBOOK_OVERALL + GOOGLE_OVERALL, data = final_trans_gl_fb_data))
#-----------------app_web
#-----------------
transpose_data <- mktg_exp_all_agg_app_web[,c("CALENDER_DATE","CHANNELS","IMPRESSIONS", "CLICKS", "COST","REVENUE","SESSIONS","TRANSACTIONS", "INSTALL")]
X <- mktg_exp_all_agg_app_web[,c("CHANNELS","COST","CALENDER_DATE")]
transpose_Date_reshape <- reshape(X, v.names = "COST", timevar = "CHANNELS", idvar = "CALENDER_DATE",direction = 'wide')
names(transpose_Date_reshape) <- gsub("COST.", "", names(transpose_Date_reshape),fixed = TRUE)
transpose_Date_reshape[is.na(transpose_Date_reshape)] <- 0L
library(data.table)
transpose_data <- data.table(transpose_data)
transpose_data_agg <- transpose_data[,list(TOT_REVENUE = sum(REVENUE),
                                           TOT_SESSIONS = sum(SESSIONS),
                                           TOT_TRANSACTIONS = sum(TRANSACTIONS),
                                           TOT_CLICKS = sum(CLICKS),
                                           TOT_IMPRESSIONS = sum(IMPRESSIONS),
                                           TOT_INSTALL = sum(INSTALL)), by = CALENDER_DATE]
transpose_data_agg <- data.frame(transpose_data_agg)
final_trans_ap_wb_data <- plyr::join(transpose_Date_reshape, transpose_data_agg)
final_trans_ap_wb_data <- final_trans_ap_wb_data[order(final_trans_ap_wb_data$CALENDER_DATE),]
final_trans_ap_wb_data$CONVERSIONS <- final_trans_ap_wb_data$TOT_TRANSACTIONS / final_trans_ap_wb_data$TOT_SESSIONS
X <- cor(scale(final_trans_ap_wb_data[,-1]))
write.csv(X,"X.csv")

summary(lm(TOT_SESSIONS ~ APP_OVERALL + WEB_OVERALL, data = final_trans_ap_wb_data[32:239,]))
summary(lm(TOT_REVENUE ~ APP_OVERALL + WEB_OVERALL, data = final_trans_ap_wb_data))



#---------------------------------------------------------------------------------------------------



X <- cor(scale(unpaid_traffic_revenue[!is.na(unpaid_traffic_revenue$UNPAID_REVENUE),-(1:2)]))
write.csv(X,"X.csv")

#--------------------------------------------------------------------------------------------------
library(data.table)
market_cost <- data.table(market_cost)
market_cost$CHANNEL <- toupper(market_cost$CHANNEL)
market_cost_all <- market_cost[!CHANNEL %in% c("BLANK","APP_OVERALL", "WEB_OVERALL", "GOOGLE_OVERALL","FACEBOOK_OVERALL")]

sum(market_cost_all[CALENDER_DATE == '2017-03-21']$REVENUE)

market_cost_all$GOOGLE_DRM <- fun_app_overall(market_cost_all$CHANNEL, "DRM")
market_cost_all$FACEBOOK_DPA_MEN <- fun_app_overall(market_cost_all$CHANNEL, "FACEBOOK_DPA_MEN")
market_cost_all$FACEBOOK_DPA_WOMEN <- fun_app_overall(market_cost_all$CHANNEL, "FACEBOOK_DPA_WOMEN")
market_cost_all$FACEBOOK_NONDPA_MEN <- fun_app_overall(market_cost_all$CHANNEL, "FACEBOOK_NONDPA_MEN")
market_cost_all$FACEBOOK_NONDPA_WOMEN <- fun_app_overall(market_cost_all$CHANNEL, "FACEBOOK_NONDPA_WOMEN")
market_cost_all$FB_APPINSTALL_ENGAGEMENTFEMALE <- fun_app_overall(market_cost_all$CHANNEL, "FB_APPINSTALL_ENGAGEMENTFEMALE")
market_cost_all$FB_APPINSTALL_ENGAGEMENTMALE <- fun_app_overall(market_cost_all$CHANNEL, "FB_APPINSTALL_ENGAGEMENTMALE")
market_cost_all$GOOGLE_APPINSTALL_ANDROID <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_APPINSTALL_ANDROID")
market_cost_all$GOOGLE_APPINSTALL_IOS <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_APPINSTALL_IOS")
market_cost_all$GOOGLE_DISPLAY_MEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_DISPLAY_MEN")
market_cost_all$GOOGLE_DISPLAY_UNISEX <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_DISPLAY_UNISEX")
market_cost_all$GOOGLE_DISPLAY_WOMEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_DISPLAY_WOMEN")
market_cost_all$GOOGLE_DRM_MEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_DRM_MEN")
market_cost_all$GOOGLE_DRM_UNISEX <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_DRM_UNISEX")
market_cost_all$GOOGLE_DRM_WOMEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_DRM_WOMEN")
market_cost_all$GOOGLE_PLA_BRAND <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_PLA_BRAND")
market_cost_all$GOOGLE_PLA_ELECTRONICS <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_PLA_ELECTRONICS")
market_cost_all$GOOGLE_PLA_MEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_PLA_MEN")
market_cost_all$GOOGLE_PLA_WOMEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_PLA_WOMEN")
market_cost_all$GOOGLE_REENGAGEMENT_ANDROID <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_REENGAGEMENT_ANDROID")
market_cost_all$GOOGLE_REENGAGEMENT_IOS <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_REENGAGEMENT_IOS")
market_cost_all$GOOGLE_SEARCH_BRAND <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_SEARCH_BRAND")
market_cost_all$GOOGLE_SEARCH_GENERIC <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_SEARCH_GENERIC")
market_cost_all$GOOGLE_SEARCH_MEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_SEARCH_MEN")
market_cost_all$GOOGLE_SEARCH_WOMEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_SEARCH_WOMEN")
market_cost_all$GOOGLE_SRM_MEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_SRM_MEN")
market_cost_all$GOOGLE_SRM_UNISEX <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_SRM_UNISEX")
market_cost_all$GOOGLE_SRM_WOMEN <- fun_app_overall(market_cost_all$CHANNEL, "GOOGLE_SRM_WOMEN")

#--------------------------------------------------------------------------------------------------
market_cost_all <- data.frame(market_cost_all)
X <- cor(scale(market_cost_all[,-(1:2)]))
write.csv(X, "X.csv")


#-----------------------------------------------------------------------------------------------------------------------
X <- market_cost_all[,-(1:2)]

lm_fit <- lm(COST ~ ., data = X)
summary(lm_fit)
xnam <- paste("x", 1:25, sep="")
fmla <- as.formula(paste("y ~ ", paste(xnam, collapse= " + ")))
# or
fmla <- reformulate(xnam, "y")
#---------------------------------------------------------------------------------------------------

transpose_data <- market_cost_all[,c("CALENDER_DATE","CHANNEL","COST","REVENUE","SESSIONS","TRANSACTIONS","IMPRESSIONS", "CLICKS")]
X <- market_cost_all[,c("CHANNEL","COST","CALENDER_DATE")]
transpose_Date_reshape <- reshape(X, v.names = "COST", timevar = "CHANNEL", idvar = "CALENDER_DATE",direction = 'wide')
names(transpose_Date_reshape) <- gsub("COST.", "", names(transpose_Date_reshape),fixed = TRUE)
transpose_Date_reshape[is.na(transpose_Date_reshape)] <- 0L

transpose_data <- data.table(transpose_data)
transpose_data_agg <- transpose_data[,list(TOT_REVENUE = sum(REVENUE),
                                           TOT_SESSIONS = sum(SESSIONS),
                                           TOT_TRANSACTIONS = sum(TRANSACTIONS),
                                           TOT_CLICKS = sum(CLICKS),
                                           TOT_IMPRESSIONS = sum(IMPRESSIONS)), by = CALENDER_DATE]
transpose_data_agg <- data.frame(transpose_data_agg)
final_trans_mkt_cost_data <- plyr::join(transpose_Date_reshape, transpose_data_agg)
# final_trans_mkt_cost_data$CONVERSIONS <- final_trans_mkt_cost_data$TOT_TRANSACTIONS / final_trans_mkt_cost_data$TOT_SESSIONS
final_trans_mkt_cost_data <- final_trans_mkt_cost_data[order(final_trans_mkt_cost_data$CALENDER_DATE),]
X <- cor(scale(final_trans_mkt_cost_data[,-1]))
write.csv(X,"X.csv")

#------------------------------------------------------------------------------------------------------------------

ga_header_new_channel <- ga_header[,c("CALENDER_DATE","NEW_CHANNEL","SESSIONS","TRANSACTIONS")]
ga_header_new_channel$NEW_CHANNEL <- toupper(ga_header_new_channel$NEW_CHANNEL)
ga_header_new_channel <- ga_header_new_channel[!is.na(ga_header_new_channel$CALENDER_DATE),]
ga_header_new_channel <- data.table(ga_header_new_channel)
ga_header_new_channel_agg <- ga_header_new_channel[,list(SESSIONS = sum(SESSIONS),
                                                         TRANSACTIONS = sum(TRANSACTIONS)),
                                                   by = list(CALENDER_DATE,NEW_CHANNEL)]

ga_header_new_channel_agg_Dt <- ga_header_new_channel[,list(SESSIONS = sum(SESSIONS),
                                                             TRANSACTIONS = sum(TRANSACTIONS)),
                                                       by = list(CALENDER_DATE)]
ga_header_new_channel_agg <- data.frame(ga_header_new_channel_agg)
X <- ga_header_new_channel_agg[,c("NEW_CHANNEL","SESSIONS","CALENDER_DATE")]
transpose_Date_reshape <- reshape(X, v.names = "SESSIONS", timevar = "NEW_CHANNEL", idvar = "CALENDER_DATE",direction = 'wide')
names(transpose_Date_reshape) <- gsub("SESSIONS.", "", names(transpose_Date_reshape),fixed = TRUE)
transpose_Date_reshape[is.na(transpose_Date_reshape)] <- 0L
final_trans_ga_header_data <- plyr::join(transpose_Date_reshape, ga_header_new_channel_agg_Dt)
final_trans_ga_header_data$CONVERSIONS <- final_trans_ga_header_data$TRANSACTIONS / final_trans_ga_header_data$SESSIONS
X <- cor(scale(final_trans_ga_header_data[,-1]))
write.csv(X,"X.csv")

#--------------------------------------------------------------------------------------

X_reg <- final_trans_mkt_cost_data[,c("TOT_SESSIONS", "DRM",	"FACEBOOK_NONDPA_WOMEN",	'GOOGLE_DISPLAY_WOMEN',	'GOOGLE_SEARCH_BRAND',	'GOOGLE_SEARCH_WOMEN')]
X_reg_norm <- data.frame(scale(X_reg))
lm_fit <- lm(TOT_SESSIONS ~ ., data = X_reg_norm)
summary(lm_fit)
# --------------------------------------------------------------------------------------

X_reg1 <- final_trans_mkt_cost_data[,c("TOT_REVENUE", "FB_APPINSTALL_ENGAGEMENTMALE",
                                       "GOOGLE_APPINSTALL_ANDROID", "GOOGLE_APPINSTALL_IOS", "GOOGLE_PLA_MEN",
                                       "GOOGLE_SEARCH_MEN", "GOOGLE_SRM_UNISEX","TOT_SESSIONS")]
X_reg1_norm <- data.frame(scale(X_reg1))
lm_fit1 <- lm(TOT_REVENUE ~ ., data = X_reg1_norm)
summary(lm_fit1)

#-------------------------------------------------------------------------------------------------------------
X_reg2 <- final_trans_ga_header_data[,c("PAID SEARCH",'SOCIAL','DIRECT','ORGANIC','BROWSER NOTIFICATIONS','SESSIONS')]

X_reg2_norm <- data.frame(scale(X_reg2))
lm_fit2 <- lm(SESSIONS ~ ., data = X_reg2_norm)
summary(lm_fit2)
plot(lm_fit2, which = 2)

X_reg3 <- final_trans_ga_header_data[,c("AFFILIATES",	"PAID SEARCH","BROWSER NOTIFICATIONS",
                                        "JIO",	"TABOOLA",	"SESSIONS",	"TRANSACTIONS")]

X_reg3_norm <- data.frame(scale(X_reg3))
lm_fit3 <- lm(TRANSACTIONS ~ ., data = X_reg3_norm)
summary(lm_fit3)
library(lm.beta)
lm.beta(lm_fit3)

lm.D9.beta <- lm.beta(lm_fit3)
coef(lm.D9.beta)
coef(lm.D9.beta,standardized=TRUE)

#-------------------------------------------------------------------------------------------------

market_cost_all[market_cost_all$SESSIONS == 0 & market_cost_all$TRANSACTIONS > 0, 1:10]

#----------------------------------------------------------------------

library(data.table)
mktg_exp_all_agg_gle_fb <- data.table(mktg_exp_all_agg_gle_fb)
fb_gl <- mktg_exp_all_agg_gle_fb[,list(IMPRESSIONS = sum(IMPRESSIONS),
                                       CLICKS = sum(CLICKS),
                                       COST = sum(COST),
                                       SESSIONS = sum(SESSIONS),
                                       TRANSACTIONS = sum(TRANSACTIONS),
                                       REVENUE = sum(REVENUE)), by = CALENDER_DATE]
fb_gl <- data.frame(fb_gl)
cr <- cor(scale(fb_gl[,-1]))

lm(SESSIONS ~ IMPRESSIONS + CLICKS + COST + TRANSACTIONS,data = fb_gl)

mktg_exp_all_agg_app_web <- data.table(mktg_exp_all_agg_app_web)

summary(lm(TOT_REVENUE ~ APP_OVERALL + WEB_OVERALL, data = final_trans_ap_wb_data[32:239,]))

app_web <-mktg_exp_all_agg_app_web[,list(IMPRESSIONS = sum(IMPRESSIONS),
                                        CLICKS = sum(CLICKS),
                                        COST = sum(COST),
                                        SESSIONS = sum(SESSIONS),
                                        TRANSACTIONS = sum(TRANSACTIONS),
                                        REVENUE = sum(REVENUE)), by = CALENDER_DATE]
app_web <- data.frame(app_web)
cr <- cor(scale(app_web[,-1]))
summary(lm(SESSIONS ~ IMPRESSIONS + CLICKS + COST + TRANSACTIONS,data = app_web))


web_app_data <- mktg_exp_all_agg_app_web[CALENDER_DATE > as.POSIXct('2016-08-31')]
web_app_data <- data.frame(web_app_data)
cor(scale(web_app_data[web_app_data$CHANNELS == 'APP_OVERALL',3:9]))

x <- data.frame(scale(final_trans_ga_header_data[,c( "REFERRALS","AFFILIATES","SMS","EMAIL","PAID SEARCH","SOCIAL","ORGANIC",
                                                     "BROWSER NOTIFICATIONS", "RELIANCE DIGITAL", "TABOOLA","TRANSACTIONS")]))
summary(lm(TRANSACTIONS ~ .,data = x))
