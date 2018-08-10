###################################################################################################
##                                                                                               ##
## Script Name           : Trends TS.R                                                           ##
## Version No            : 0.99.878                                                              ##
## Script Author         : Sayed Isa                                                             ##
## Requested By          : Pallavi Gurjar                                                        ##
## Creation Date         : 03-03-2017                                                            ##
## Project Name          : TREND ANALYSIS                                                        ##
##                                                                                               ##
###################################################################################################


library(tseries)
adf.test(lm(BASE_YEAR_WEEK_AGG$NET_SALE ~ BASE_YEAR_WEEK_AGG$WEEK_NO, 
            data = BASE_YEAR_WEEK_AGG)$residuals, k = 1)
# fit = lm(BASE_YEAR_WEEK_AGG$NET_SALE ~ BASE_YEAR_WEEK_AGG$WEEK_NO, data = BASE_YEAR_WEEK_AGG)
# summary(fit)
# TRAINTS = BASE_YEAR_WEEK_AGG[1:148,]
BASE_DATA = BASE_YEAR_WEEK_AGG[,4]
BASE_5 = BASE_YEAR_WEEK_AGG[,5]
BASE_5 = BASE_AGG_DAY_WEEK[,5]
BASE_6 = BASE_YEAR_WEEK_AGG[,6]
BASE_7 = BASE_YEAR_WEEK_AGG[,7]
BASE_8 = BASE_YEAR_WEEK_AGG[,8]
BASE_9 = BASE_YEAR_WEEK_AGG[,9]
library("forecast", lib.loc="~/R/win-library/3.3")
# library(reshape2)

# TRENDts = MTSplot(BASE_YEAR_WEEK_AGG[,-c(1,2,3)])

TRENDts = ts(BASE_DATA, frequency = 52, start = c(1))
# TRENDts_RESHAPE = reshape(TRENDts,idvar = 'YEAR', timevar = 'ACTUAL_WEEK', direction = 'wide')
# TRENDS_ETS = ets(TRENDts)
summary(TRENDts)
plot.ts(TRENDts)
abline(reg = lm(TRENDts ~ time(TRENDts)))
cycle(TRENDts)
plot(aggregate(TRENDts, FUN = mean))
boxplot(TRENDts ~ cycle(TRENDts))
# fitts = stl(TRENDts, s.window = 'period')
# plot(fitts)
seasonplot(TRENDts)
# TS_1 = HoltWinters(TRENDts, beta = F, gamma = F)
# TS_2 = HoltWinters(TRENDts, gamma = F)
# TS_3 = HoltWinters(TRENDts)

# accuracy(TS_1)
# forecast(TS_1,3)

adf.test(BASE_DATA)

kpss.test(BASE_DATA, null = 'Level')
kpss.test(BASE_DATA, null = 'Trend')

acf(BASE_DATA)
pacf(BASE_DATA)

AR_0 = Arima(BASE_DATA, order = c(0,1.5))
AR_1 = Arima(BASE_DATA,order = c(0,1,1), seasonal = list(order = c(0,1,0),period = 52),
             xreg = cbind(BASE_5,BASE_6,BASE_8))
AR_11 = Arima(BASE_DATA,order = c(0,1,1), seasonal = list(order = c(0,1,0),period = 52))
AR_10 = Arima(BASE_DATA,order = c(1,1,0),seasonal = list(order = c(1,1,0),period = 52))
# AR_101 = Arima(BASE_DATA,order = c(0,1,2), seasonal = list(order = c(0,1,0),period = 52))
# AR_1011 = Arima(BASE_DATA,order = c(0,1,2), seasonal = list(order = c(1,1,1),period = 52))
summary(AR_0)
summary(AR_11)
Box.test(res, type = 'Ljung-Box')
plot(forecast.Arima(AR_1, 2, xreg = A_mean))

forecast(AR_1, 2, xreg = cbind(BASE_5,BASE_6,BASE_8))
forecast(AR_11,4)
plot(forecast(AR_10,6))
BASE_YEAR_WEEK_AGG[145:148,]$NET_SALE



# TS_4 = ets(BASE_DATA)
# forecast(TS_4,6)

auto.arima(BASE_DATA)
accuracy(AR_1)
res = residuals(AR_0)
tsdisplay(BASE_DATA)
tsdisplay(res)
Ab = forecast(AR_0,6)
AR_2 = Arima(BASE_DATA, order = c(2,1,0), seasonal = list(order = c(0,1,4),period = 52))
summary(AR_2)
AR_2 = Arima(BASE_DATA, order = c(4,1,0), seasonal = list(order = c(0,1,0),period = 52))


# library(MTS)
# cor(BASE_YEAR_WEEK_AGG[,-c(1,2,3)])
# VAR(BASE_YEAR_WEEK_AGG, p = 1 )
# library(DBI)
# acf(BASE_YEAR_WEEK_AGG[,-c(1,2)], lag.max = 4)
# attach(BASE_YEAR_WEEK_AGG)
# fitr = lm(NET_SALE ~ NET_QTY + U_CLASS + U_BRICKS + U_ARTICLES + U_CUSTS,
#             data = BASE_YEAR_WEEK_AGG)
# summary(fitr)

# ## Transformation of variable
# BOX_BT = BoxCox(BASE_DATA, lambda = 0.5)
# 
# TR_ts = ts(BOX_BT, frequency = 52, start = c(1))
# TRENDts_RESHAPE = reshape(TRENDts,idvar = 'YEAR', timevar = 'ACTUAL_WEEK', direction = 'wide')
# # TRENDS_ETS = ets(TRENDts)
# summary(TR_ts)
# plot.ts(TR_ts)
# abline(reg = lm(TR_ts ~ time(TR_ts)))
# cycle(TR_ts)
# plot(aggregate(TR_ts, FUN = mean))
# boxplot(TR_ts ~ cycle(TR_ts))
# fitts = stl(TRENDts, s.window = 'period')
# plot(fitts)
# seasonplot(TRENDts)
# TS_1 = HoltWinters(TRENDts, beta = F, gamma = F)
# TS_2 = HoltWinters(TRENDts, gamma = F)
# TS_3 = HoltWinters(TRENDts)
# 
# accuracy(TS_1)
# forecast(TS_1,3)
# adf.test(BOX_BT)
# kpss.test(BOX_BT, null = 'Level')
# kpss.test(BOX_BT, null = 'Trend')
# acf(BOX_BT)
# pacf(BOX_BT)
# Acf(BASE_DATA)
# Pacf(BASE_DATA)
# AR_0 = Arima(BASE_DATA)
# AR_1 = Arima(BOX_BT,order = c(2,1,0), seasonal = list(order = c(0,1,0),period = 52))
# summary(AR_1)
# Box.test(res, type = 'Ljung-Box')
# forecast(AR_1,6)
# plot(forecast(AR_2,6))
# BASE_YEAR_WEEK_AGG[105:110,]$NET_SALE
# TS_4 = ets(BASE_DATA)
# forecast(TS_4,6)
# forecast(auto.arima(BASE_DATA))
# accuracy(AR_2)
# res = residuals(AR_2)
# tsdisplay(BASE_DATA)
# tsdisplay(res)
# Ab = forecast(AR_2,6)
# AR_2 = Arima(BASE_DATA, order = c(2,1,0), seasonal = list(order = c(0,1,4),period = 52))
# summary(AR_2)
# AR_2 = Arima(BASE_DATA, order = c(4,1,0), seasonal = list(order = c(0,1,0),period = 52))

plot(log(TRENDts))
plot(diff(diff(log(TRENDts))))

TREND_5 = ts(BASE_5, frequency = 52, start = c(1))
TREND_6 = ts(BASE_6, frequency = 52, start = c(1))
TREND_7 = ts(BASE_7, frequency = 52, start = c(1))
TREND_8 = ts(BASE_8, frequency = 52, start = c(1))
TREND_9 = ts(BASE_9, frequency = 52, start = c(1))

tsdisplay(TREND_5)
auto.arima(TREND_5)
seasonplot(TREND_5)

tsdisplay(TREND_6)
auto.arima(TREND_6)
seasonplot(TREND_6)

# tsdisplay(TREND_7)
# auto.arima(TREND_7)
# seasonplot(TREND_7)

tsdisplay(TREND_8)
auto.arima(TREND_8)
seasonplot(TREND_8)

# tsdisplay(TREND_9)
# auto.arima(TREND_9)
# seasonplot(TREND_9)

vif(lm(NET_SALE ~ NET_QTY + U_CLASS + U_ARTICLES))   ## Multicollinearity checking
summary(lm(NET_SALE ~ NET_QTY + U_CLASS + U_ARTICLES)) ## Variables retained

AR_5 = Arima(BASE_5, order = c(0,1,2), seasonal = list(order = c(0,1,0), period = 52))
summary(AR_5)

AR_6 = Arima(BASE_6, order = c(1,1,1), seasonal = list(order = c(0,1,0), period = 52))
summary(AR_6)

AR_8 = Arima(BASE_8, order = c(0,1,1), seasonal = list(order = c(0,1,0), period = 52))
summary(AR_8)

A_5 = forecast(AR_5,4)

A_6 = forecast(AR_6,4)

A_8 = forecast(AR_8,4)

A_5m = A_5$mean

A_6m = A_6$mean

A_8m = A_8$mean

write.csv(BASE_AGG_DAY_WEEK, file = 'Trends_Day_wise.csv')
getwd()

q()
