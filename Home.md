**MOP Analysis**



######################################################################################
#                                                                                    #
#                                                                                    #
#                             Project Name : MOP_Value                               # 
#                                     Date : 31/1/2018                               #
#                            Script Writer : Ritu Sharma                             #
#                                  Version : V1                                      #
#                                Data Used : "Value-fresh,SB,SB Mart,                #
#                                             SB NonRCSPL,Smart"                     #
#                                 Period   :  JUN-1-2017 to jan-31-2018              #
#                                                                                    #
# Filters used : Mobile No shd be 10 digits and start with 9,8,7,                    #
# removed customers who's MOP <                                                      #
#                                                                                    #   
######################################################################################


options(java.parameters = "-Xmx8024m")
library(DBI)
library(rJava)
library(RJDBC)
jdbcDriver <- JDBC(driverClass = "com.sap.db.jdbc.Driver", classPath = "/usr/sap/hdbclient/ngdbc.jar")
# jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_ANALYST" ,"Analyst$123")
jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_RUSER" ,"RRa@1234")


###RR_ANALYST.AYUSH_MOP_TICKET(earlier table)
Sys.time()
MOP_data <- dbGetQuery(jdbcConnection, 
                        " select *
                           FROM RR_ANALYST.AYUSH_MOP_FINAL_2 
                           where mobile <> ''
                           and LENGTH(MOBILE) = 10 ")
Sys.time()

dbDisconnect(jdbcConnection) 

#### data backup for MOP data
#save.image(file = '.RData', compress = TRUE)
save(MOP_data, file="Backup_MOPdata_1june17_28feb18.RData",compress = TRUE)

##################################################################################################################################
### Exploratory and Cleaning 
library(data.table)

head(MOP_data)
setDT(MOP_data)
##customers mapping to mobile
#for one cust_id
# x = MOP_data[,.(mob=length(unique(MOBILE))),by=CUSTOMER_NO]
# x[,.N,by=mob]

#Mobile mapping to customers
#x = MOP_data[,.(cust=length(unique(CUSTOMER_NO))),by=MOBILE]
#x[,.N,by=cust]

str(MOP_data)

#### 12681961 unique Customers_no,unique Mobile = 11040626,dim =80928381,15 
length(unique(MOP_data$CUSTOMER_NO ))
length(unique(MOP_data$MOBILE ))

### checking for NA's
sum(is.na(MOP_data))

### UNIQUE MOPs
length(unique(MOP_data$TENDER_DESC))


#########Deleting Entries with invalid Mobile number ### 190883 Invalid mobiles

MOP_data <- MOP_data[!(MOBILE %like% "-")]
MOP_data <- MOP_data[!(MOBILE %in% c('9999999999', '8888888888' ,'7777777777', '6666666666','9444444444','7222222222'))] ###70193938

#########Deleting Entries with tender desc as "ROUNDING" 

MOP_data <- MOP_data[!(TENDER_DESC  %in% c("ROUNDING"))] ####53429930


#### Creating TKT & MOB_TKT Column -----1 min

 ##MOP_data[,TKT:= paste(TRANS_DATE,TICKET_START_TIME,STORE_NO,POS_NO,TICKET_NO,sep= "_")]

MOP_data[,MOB_TKT:= paste(TRANS_DATE,TICKET_START_TIME,STORE_NO,POS_NO,TICKET_NO,MOBILE,sep= "_")]
 
###### Removing Duplicate rows in data if any 
dim(MOP_data)
MOP_data <- unique(MOP_data)
dim(MOP_data)
######## Combining Different MOP into 8 (from 27 to 8)------2mins
Sys.time()

MOP_data[, TENDER_DESC_AGG := ifelse(
  TENDER_DESC == "CASH","CASH",ifelse(
    TENDER_DESC == "PayTm","PayTm",ifelse(
        TENDER_DESC %in% c("DR/CR CARD","Online EFT"),"CARD",ifelse(
          TENDER_DESC %in% c("Jio Wallet ","Offline Jio Money"),"Jio Wallet",ifelse(
            TENDER_DESC == "Mobikwik","Mobikwik",ifelse(
              TENDER_DESC %in% c("SODEXHO MEAL","Sodexo Meal Card Number",
                                 "Sodexho Card","ACOR/TICKET MEAL","Accord Meal Cards"),"Sodexho/ACOR","Others"))))))]
Sys.time()


### UNIQUE MOP
length(unique(MOP_data$TENDER_DESC_AGG))


########## Count of Distinct MOP used,SALES for each Mobile 
Sys.time()
MOP_Mobilewise_Count <- MOP_data[,.( DIS_MOP_Overall = length(unique(TENDER_DESC_AGG)),
                                    MEDIA_AMOUNT = sum(MEDIA_AMOUNT), Total_Tickets = length(unique(MOB_TKT))), by = 'MOBILE'] ##dim 9463126 4
Sys.time()
############### Deleting One Timers

head(MOP_Mobilewise_Count)
One_Timers <-MOP_Mobilewise_Count[Total_Tickets==1,.(MOBILE)]

MOP_data <- MOP_data[!(MOBILE %in% One_Timers$MOBILE) ] ### 62652015 

dim(MOP_data)

MOP_Mobilewise_Count <- MOP_data[,.( DIS_MOP_Overall = length(unique(TENDER_DESC_AGG)),
                                     MEDIA_AMOUNT = sum(MEDIA_AMOUNT), Total_Tickets = length(unique(MOB_TKT))), by = 'MOBILE'] ##


############################  SINGLE_MODE #######################################

MOP_SM  <- MOP_Mobilewise_Count[(DIS_MOP_Overall == 1 ),.(MOBILE)]

### To get count for each MOP used by customers who use just one MOP 

##### Based on Number of MOP used  
MOP_Distinct <-MOP_data[,.(MOBILE,TENDER_DESC_AGG,MEDIA_AMOUNT)] 

MOP_Distinct <- merge(MOP_Distinct,MOP_Mobilewise_Count[,.(MOBILE,DIS_MOP_Overall)],by = "MOBILE",all.x=TRUE)

MOP_1 <- MOP_Distinct[DIS_MOP_Overall==1 ,
                      .(COUNT=length(unique(MOBILE)),SALES=sum(MEDIA_AMOUNT)),
                      by=TENDER_DESC_AGG][order(-COUNT)]

################################################################################################################

## MOP Data after removing Single Mode ##32548561

MOP_data_rm_SM <- MOP_data[!(MOBILE %in% MOP_SM$MOBILE),.(MOBILE,TENDER_DESC_AGG,MEDIA_AMOUNT,MOB_TKT)]


#############################################  TWIN MODE  ########################################################
# Who have used only two mode equally for all purchases, with no purchase having more than 1 mode at a time


#### aggregating wrt MOB_TKT
## Unique Tickets = 30408956

Sys.time()
MOP_MOBTKTwise_Count <- MOP_data_rm_SM[,.( DISTINCT_MOP = length(unique(TENDER_DESC_AGG)), ###8 mins
                                    MEDIA_AMOUNT = sum(MEDIA_AMOUNT) )
                                    ,by = .(MOB_TKT,MOBILE)]
Sys.time()

############### Joining Overall num(MOP) used Column

MOP_MOBTKTwise_Count <- merge( MOP_MOBTKTwise_Count,(MOP_Mobilewise_Count[,.(MOBILE,DIS_MOP_Overall)]),
                               by = "MOBILE", all.x=TRUE)



MOP_Single_per_Ticket <- MOP_MOBTKTwise_Count[DISTINCT_MOP == 1,.(MOBILE = unique(MOBILE))]

MOP_Multiple_per_Ticket <- MOP_MOBTKTwise_Count[DISTINCT_MOP > 1,.(MOBILE = unique(MOBILE))]

MOP_not_common <- MOP_Single_per_Ticket[!(MOBILE %in% intersect(MOP_Single_per_Ticket$MOBILE,MOP_Multiple_per_Ticket$MOBILE))]

MOP_Single_per_Ticket_TM <- MOP_MOBTKTwise_Count[DISTINCT_MOP == 1 & DIS_MOP_Overall==2 & MOBILE %in% MOP_not_common$MOBILE]


############# Flagging for each MOP

MOP_Flag <- MOP_data_rm_SM[,.(MOBILE,TENDER_DESC_AGG,CASH_Flag =ifelse(TENDER_DESC_AGG=="CASH",1,0),
                                 CARD_Flag =ifelse(TENDER_DESC_AGG=="CARD",1,0),
                                 `Sodexho/ACOR_Flag` =ifelse(TENDER_DESC_AGG=="Sodexho/ACOR",1,0),
                                 Jio_Wallet_Flag =ifelse(TENDER_DESC_AGG=="Jio Wallet",1,0),
                                 Mobikwik_Flag =ifelse(TENDER_DESC_AGG=="Mobikwik",1,0),
                                 Others_Flag =ifelse(TENDER_DESC_AGG=="Others",1,0),
                                 PayTm_Flag =ifelse(TENDER_DESC_AGG=="PayTm",1,0))]

MOP_Flag_Agg <- MOP_Flag[,.(Total_Trans=length(TENDER_DESC_AGG),CASH=sum(CASH_Flag),
                             CARD=sum(CARD_Flag),
                            `Sodexho/ACOR`=sum(`Sodexho/ACOR_Flag`),
                            PayTm=sum(PayTm_Flag),
                            Jio_Wallet= sum(Jio_Wallet_Flag),
                            Mobikwik=sum(Mobikwik_Flag),
                            Others=sum(Others_Flag)),by=MOBILE]


                      
                      

####### Findidng proportions for different MOP's
cols <- names(MOP_Flag_Agg)[c(3:9)]

MOP_Mobilewise_Prop <- MOP_Flag_Agg[, sapply(.SD, function(x) round(x/MOP_Flag_Agg$Total_Trans*100,2)), .SDcols = cols]
MOP_Mobilewise_Prop <- data.table(MOP_Mobilewise_Prop)

################## Finding Dominant Mode 

MOP_Mobilewise_Prop_Dominat <- data.table(colnames(MOP_Mobilewise_Prop)[apply(MOP_Mobilewise_Prop,1,which.max)])

MOP_Mobilewise_Prop[, MaxProp := apply(MOP_Mobilewise_Prop,1,max)]

MOP_Mobilewise_Prop <- cbind.data.frame(MOP_Mobilewise_Prop,Dominant_Mode = MOP_Mobilewise_Prop_Dominat$V1)

#################### Adding Mobile Column to MOP_Mobilewise_Prop

MOP_Mobilewise_Prop <- cbind(MOBILE=MOP_Flag_Agg$MOBILE,MOP_Mobilewise_Prop)
MOP_Mobilewise_Prop=data.table(MOP_Mobilewise_Prop)
class(MOP_Mobilewise_Prop)


######################## Common between MOP_Mobilewise_Prop and MOP_Single_per_Ticket

MOP_Mobilewise_TM_prop <- MOP_Mobilewise_Prop[MOBILE %in% MOP_Single_per_Ticket_TM[,MOBILE]]


####### Checking Proportions
Sys.time()
MOP_Mobilewise_TM_prop[ ,':='(TAG = ifelse(	CASH == 50 	&	CASH == 	CARD	,	"CASH _CARD"	,ifelse(
  	CASH == 50	&	CASH == 	Jio_Wallet	,	"CASH _Jio_Wallet"	,ifelse(
    	CASH == 50	&	CASH == 	Mobikwik	,	"CASH _Mobikwik"	,ifelse(
        CASH == 50	&	CASH == 	PayTm	,	"CASH _PayTm"	,ifelse(
          CASH == 50	&	CASH == 	`Sodexho/ACOR`	,	"CASH _Sodexho/ACOR"	,ifelse(
            CASH == 50	&	CASH == 	Others	,	"CASH _Others"	,ifelse(
              CARD == 50	&	CARD == 	Jio_Wallet	,	"CARD _Jio_Wallet"	,ifelse(
                 CARD == 50	&	CARD == 	Mobikwik	,	"CARD _Mobikwik"	,ifelse(
                	 CARD == 50	&	CARD == 	PayTm	,	"CARD _PayTm"	,ifelse(
                     CARD == 50	&	CARD == 	`Sodexho/ACOR`	,	"CARD _Sodexho/ACOR"	,ifelse(
                       CARD == 50	&	CARD == 	Others	,	"CARD _Others"	,ifelse(
                         Jio_Wallet == 50	&	Jio_Wallet == 	Mobikwik	,	"Jio_Wallet _Mobikwik"	,ifelse(
                           Jio_Wallet == 50	&	Jio_Wallet == 	PayTm	,	"Jio_Wallet _PayTm"	,ifelse(
                             Jio_Wallet == 50	&	Jio_Wallet == 	`Sodexho/ACOR`	,	"Jio_Wallet _Sodexho/ACOR"	,ifelse(
                               Jio_Wallet == 50	&	Jio_Wallet == 	Others	,	"Jio_Wallet _Others"	,ifelse(
                                 Mobikwik == 50	&	Mobikwik == 	PayTm	,	"Mobikwik _PayTm"	,ifelse(
                                    Mobikwik == 50	&	Mobikwik == 	`Sodexho/ACOR`	,	"Mobikwik _Sodexho/ACOR"	,ifelse(
                                      Mobikwik == 50	&	Mobikwik == 	Others	,	"Mobikwik _Others"	,ifelse(
                                        PayTm == 50	&	PayTm == 	`Sodexho/ACOR`	,	"PayTm _Sodexho/ACOR"	,ifelse(
                                          PayTm == 50	&	PayTm == 	Others	,	"PayTm _Others"	,ifelse(
                                            `Sodexho/ACOR` == 50	&	`Sodexho/ACOR` == 	Others	,	"Sodexho/ACOR _Others"	,"NA" 
                                                      ))))))))))))))))))))))]
                                                        

MOP_TM <- MOP_Mobilewise_TM_prop[!TAG == "NA",.(MOBILE)]


################################################################################################################

## MOP Data after removing Single Mode and Twin Mode

MOP_data_rm_SMTM <- MOP_data_rm_SM[!(MOBILE %in% MOP_TM$MOBILE)]


#############################################  SPLIT_SINGLE  ###################################################



MOP_SPLIT_SINGLE <- MOP_not_common[!(MOBILE %in% MOP_TM$MOBILE)]


################################################################################################################

## MOP Data after removing Single Mode,Twin Mode and Split_Single 

MOP_data_rm_SMTMSpltSngl <- MOP_data_rm_SMTM[!(MOBILE %in% MOP_SPLIT_SINGLE$MOBILE)]


#############################################  Regular Multiple Dominant Mode  ###################################################

MOP_MOBTKTwise_freq <- MOP_data[,.(TOT_Tickets = length(unique(MOB_TKT)),
                                   TOT_MOP=length(unique(TENDER_DESC_AGG)) ) , by ="MOBILE"]



MOP_Multiple_per_ticket_Agg <- MOP_MOBTKTwise_Count[DISTINCT_MOP > 1,
                                                   .(Count_TKT = length(unique(MOB_TKT))),
                                                   by= .(MOBILE)] #6735145

MOP_RMDM_Prop <- merge(MOP_Multiple_per_ticket_Agg, MOP_MOBTKTwise_freq, by="MOBILE", all.x=TRUE)
MOP_RMDM_Prop[,Ratio := round((Count_TKT/TOT_Tickets)*100,2)]
### Adding Dominant Mode and its proportion 
MOP_RMDM_Prop <- merge(MOP_RMDM_Prop, MOP_Mobilewise_Prop[,.(MOBILE,MaxProp,Dominant_Mode)], by="MOBILE", all.x=TRUE)



MOP_RMDM <- MOP_RMDM_Prop[ Ratio >= 50 & MaxProp >33 ,.(MOBILE)]


################################################################################################################

## MOP Data after removing Single Mode, Twin Mode,Single_Split and Regular Multiple Dominant Mode
#dim()   

MOP_data_rm_SMTMSpltSnglRMDM <- MOP_data_rm_SMTMSpltSngl[!(MOBILE %in% MOP_RMDM$MOBILE)] 

 
#############################################  Split Multiple  ###################################################

MOP_SPLIT_MULTIPLE <- MOP_data_rm_SMTMSpltSnglRMDM[,.(MOBILE = unique(MOBILE)) ]



#################################################  Last MOP Repeat ######################################### 
 ######### Code to get MOP in row for max_date , second_max_date, min_date , second_min_date else NA customer_wise  
Sys.time()

library(data.table)
setDT(MOP_data)
library(lubridate)
############ for two timers MAX1_DATE == MIN2_DATE & MIN1_DATE == MAX2_DATE and for 3 timers MAX2_DATE == MIN2_DATE
## 11 mins
Sys.time()
Min_Max_Date <- unique(MOP_data[,list(MOBILE, TRANS_DATE = substr(MOB_TKT,1,19))])[, list(MAX1_DATE = max(TRANS_DATE),
                                  MAX2_DATE = unique(TRANS_DATE[order(TRANS_DATE, decreasing = TRUE)])[2], 
                                  MIN1_DATE = min(TRANS_DATE),
                                  MIN2_DATE = unique(TRANS_DATE[order(TRANS_DATE)])[2]),
                           by = list(MOBILE)]
Min_Max_Date <- unique(Min_Max_Date)

Sys.time()
All_Cust <- merge(Min_Max_Date, unique(MOP_data[,list(MOBILE, TRANS_DATE = substr(MOB_TKT,1,19),TENDER_DESC_AGG)])
                 , by = c('MOBILE'), all.y = TRUE)

setkey(All_Cust,'NULL')

Sys.time()

All_Cust_MOP <- All_Cust[, list(MOBILE, 
                                       TENDER_DESC_MAX1 = ifelse(MAX1_DATE == TRANS_DATE, TENDER_DESC_AGG, NA),
                                       TENDER_DESC_MAX2 = ifelse(MAX2_DATE == TRANS_DATE, TENDER_DESC_AGG, NA),
                                       TENDER_DESC_MIN1 = ifelse(MIN1_DATE == TRANS_DATE, TENDER_DESC_AGG, NA),
                                       TENDER_DESC_MIN2 = ifelse(MIN2_DATE == TRANS_DATE, TENDER_DESC_AGG, NA))]

All_Cust_MOP <- All_Cust_MOP[!(is.na(TENDER_DESC_MAX1) & is.na(TENDER_DESC_MAX2) & is.na(TENDER_DESC_MIN1) & is.na(TENDER_DESC_MIN2))]

All_Cust_MOP <- merge(All_Cust_MOP,MOP_Mobilewise_Count[,.(MOBILE,Total_Tickets)] ,by = "MOBILE",all.x = TRUE )

Sys.time()

#################################  Last MOP repeat for Complete data ################
## 11 mins

Sys.time()
All_Cust_MOP_Agg <- merge(
  All_Cust_MOP[, .(CNT_MAX1 = ifelse(!is.na(TENDER_DESC_MAX1),TENDER_DESC_MAX1, '0'),
                   CNT_MAX2 = ifelse(!is.na(TENDER_DESC_MAX2), TENDER_DESC_MAX2, '0')), 
               by = .(MOBILE)][,.(CNT_MAX1 = length(unique(CNT_MAX1)) - 1,
                                  CNT_MAX2 = length(unique(CNT_MAX2)) - 1),
                               by = .(MOBILE)] ,
  All_Cust_MOP[, .(CT_MAX_1 = TENDER_DESC_MAX1[order(TENDER_DESC_MAX1)],
                   CT_MAX_2 = TENDER_DESC_MAX2[order(TENDER_DESC_MAX2)]),
               by = .(MOBILE)][CT_MAX_1 == CT_MAX_2 & !is.na(CT_MAX_1) & 
                                 !is.na(CT_MAX_2)][,.(COM_TD_MAX = length(CT_MAX_1)),
                                                   by = .(MOBILE)]
  ,by = 'MOBILE', all.x = TRUE)

All_Cust_MOP_Agg[is.na(COM_TD_MAX)]$COM_TD_MAX <- 0
Sys.time()


#################################  Last MOP repeat for SPLIT SINGLE(exact match) ################


MOP_SPLIT_SINGLE_LMR <- All_Cust_MOP_Agg[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE & CNT_MAX1 == CNT_MAX2 & CNT_MAX2 == COM_TD_MAX ,
                                         .(MOBILE) ]


#################################  Last MOP repeat for SPLIT MULTIPLE(exact match) ################


MOP_SPLIT_MULTIPLE_LMR <- All_Cust_MOP_Agg[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE & CNT_MAX1 == CNT_MAX2 & CNT_MAX2 == COM_TD_MAX ,
                                           .(MOBILE) ]


############################### Last MOP repeat(atleast one) ################################

##MOP_LMR <- All_Cust_MOP_Agg[!(MOBILE %in% c(unique(MOP_SPLIT_MULTIPLE_LMR$MOBILE,MOP_SPLIT_SINGLE_LMR$MOBILE)))
 #                                          & COM_TD_MAX > 0  , .(MOBILE) ]



#################################  All_Cust_MOP ordered #############################
Sys.time()
All_Cust_MOP_ordered <- All_Cust_MOP[,.(Total_Tickets,
                                         CT_MAX_1 = TENDER_DESC_MAX1[order(TENDER_DESC_MAX1)],
                                         CT_MAX_2 = TENDER_DESC_MAX2[order(TENDER_DESC_MAX2)],
                                         CT_MIN_1 = TENDER_DESC_MIN1[order(TENDER_DESC_MIN1)],
                                         CT_MIN_2 = TENDER_DESC_MIN2[order(TENDER_DESC_MIN2)]),
                                     by = .(MOBILE)]

Sys.time()





##########################################  Switch from One mode to Another ##########################################################



########################################### CARD  ########################################################


All_Cust_Mode <- All_Cust_MOP_ordered[(CT_MAX_1 == "CARD" | CT_MAX_2 == "CARD"),.(MOBILE =unique(MOBILE))]

#Modes <- c("CASH","CARD","PayTm","Jio Wallet","Mobikwik","Others","Sodexho/ACOR")

###### Two timers
###for two timers MAX1_DATE == MIN2_DATE & MIN1_DATE == MAX2_DATE
Sys.time()
MOP_CARD_to_Sodexo_2 <- All_Cust_MOP_ordered[!(MOBILE %in% All_Cust_Mode$MOBILE) & Total_Tickets == 2 &    #!is.na(CT_MAX_1) | !is.na(CT_MAX_2) | !is.na(CT_MIN_1) | !is.na(CT_MIN_2) & 
                                                     CT_MIN_1 == "CARD" & CT_MAX_1 == "`Sodexho/ACOR`"][,.(unique(MOBILE))]

Sys.time()

##### Three timers
### For three timers MAX2_DATE == MIN2_DATE
Sys.time()

MOP_CARD_to_Sodexo_3 <- All_Cust_MOP_ordered[!(MOBILE %in% All_Cust_Mode$MOBILE) & Total_Tickets == 3 & #!is.na(CT_MAX_1) | !is.na(CT_MAX_2) | !is.na(CT_MIN_1) | !is.na(CT_MIN_2) & 
                            CT_MIN_1 == "CARD" & CT_MAX_1 == "`Sodexho/ACOR`" & 
                              CT_MAX_2 =="`Sodexho/ACOR`"][,.(MOBILE)]

Sys.time()

###Four and above times
Sys.time()

MOP_CARD_to_Sodexo_4abv <- All_Cust_MOP_ordered[!(MOBILE %in% All_Cust_Mode$MOBILE) & Total_Tickets > 3 & 
                                 CT_MAX_1 == "`Sodexho/ACOR`" & CT_MIN_1 == "CARD" &
                                 CT_MAX_1 == CT_MAX_2 & CT_MIN_1 == CT_MIN_2][,.(MOBILE)]

Sys.time()



############################################  CASH  ##########################################################


All_Cust_Mode <- All_Cust_MOP_ordered[(CT_MAX_1 == "CASH" | CT_MAX_2 == "CASH"),.(MOBILE =unique(MOBILE))]

#Modes <- c("CARD","PayTm","Jio Wallet","Mobikwik","Others","`Sodexho/ACOR`")

###### Two timers
###for two timers MAX1_DATE == MIN2_DATE & MIN1_DATE == MAX2_DATE
Sys.time()
MOP_CASH_to_Sodexo_2 <- All_Cust_MOP_ordered[!(MOBILE %in% All_Cust_Mode$MOBILE) & Total_Tickets == 2 &    #!is.na(CT_MAX_1) | !is.na(CT_MAX_2) | !is.na(CT_MIN_1) | !is.na(CT_MIN_2) & 
                                              CT_MIN_1 == "CASH" & CT_MAX_1 == "`Sodexho/ACOR`"][,.(unique(MOBILE))]

Sys.time()

##### Three timers
### For three timers MAX2_DATE == MIN2_DATE
Sys.time()

MOP_CASH_to_Sodexo_3 <- All_Cust_MOP_ordered[!(MOBILE %in% All_Cust_Mode$MOBILE) & Total_Tickets == 3 & #!is.na(CT_MAX_1) | !is.na(CT_MAX_2) | !is.na(CT_MIN_1) | !is.na(CT_MIN_2) & 
                                              CT_MIN_1 == "CASH" & CT_MAX_1 == "`Sodexho/ACOR`" & 
                                              CT_MAX_2 =="`Sodexho/ACOR`"][,.(MOBILE)]

Sys.time()

###Four and above times
Sys.time()

MOP_CASH_to_Sodexo_4abv <- All_Cust_MOP_ordered[!(MOBILE %in% All_Cust_Mode$MOBILE) & Total_Tickets > 3 & 
                                                 CT_MAX_1 == "`Sodexho/ACOR`" & CT_MIN_1 == "CASH" &
                                               CT_MAX_1 == CT_MAX_2 & CT_MIN_1 == CT_MIN_2][,.(MOBILE)]

Sys.time()






################# Journey from CASH to CARD to Other MOP 
All_Cust_Card <- All_Cust_MOP_ordered[CT_MAX_1 == "CARD" | CT_MIN_1 == "CARD",.(MOBILE)]
MOP_Card_Users_exc_max <- MOP_data[TENDER_DESC_AGG == 'CARD',list(MOBILE = unique(MOBILE))][!(MOBILE %in% All_Cust_Card$MOBILE) ]



#Modes <- c("CARD","PayTm","Jio Wallet","Mobikwik","Others","`Sodexho/ACOR`")
##### Three timers
### For three timers MAX2_DATE == MIN2_DATE
Sys.time()

MOP_Journey_to_Others_3 <- All_Cust_MOP_ordered[MOBILE %in% MOP_Card_Users_exc_max$MOBILE][ Total_Tickets == 3 & #!is.na(CT_MAX_1) | !is.na(CT_MAX_2) | !is.na(CT_MIN_1) | !is.na(CT_MIN_2) & 
                                                      CT_MAX_1 != "CARD" & CT_MAX_2 != "CARD" & 
                                                      CT_MAX_1 == "Others" & CT_MAX_2 =="Others"  &
                                                      CT_MIN_1 == "CASH"][,.(MOBILE)]

Sys.time()


###Four and above times
Sys.time()

MOP_Journey_to_Others_4abv <- All_Cust_MOP_ordered[MOBILE %in% MOP_Card_Users_exc_max$MOBILE][ Total_Tickets > 3 & 
                                CT_MAX_1 != "CARD" & CT_MAX_1 == "Others" & CT_MIN_1 == "CASH" & # CT_MIN_1 != "CARD" & CT_MIN_1 != "CARD" &
                                  CT_MAX_1 == CT_MAX_2 & CT_MIN_1 == CT_MIN_2 ]

Sys.time()






########################################################################################################################################
############################################################   Data For Graphs     #####################################################




#######################################  CARD Analysis #############################

#### for MOB_TKT
MOP_card_TKT <- MOP_data[TENDER_DESC_AGG == "CARD", .(MOB_TKT = (unique(MOB_TKT)))]
length(unique(MOP_card_TKT$MOB_TKT))

MOP_data[MOB_TKT %in% MOP_card_TKT$MOB_TKT ,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

#### for MOBILE
MOP_card_Mobile <- MOP_data[TENDER_DESC_AGG == "CARD", .(MOBILE = unique(MOBILE))]
length(unique(MOP_card_Mobile$MOBILE))

MOP_data[MOBILE %in% MOP_card_Mobile$MOBILE ,.(length(unique(MOBILE))),by=TENDER_DESC_AGG][order(-V1)]



#######################################  Paytm Analysis #############################

### MOB_TKT
MOP_PayTm_TKT <- MOP_data[TENDER_DESC_AGG == "PayTm", .(MOB_TKT = unique(MOB_TKT))]
length(unique(MOP_PayTm_TKT$MOB_TKT))

MOP_data[MOB_TKT %in% MOP_PayTm_TKT$MOB_TKT ,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

#### for MOBILE
MOP_PayTm_Mobile <- MOP_data[TENDER_DESC_AGG == "PayTm", .(MOBILE = unique(MOBILE))]
length(unique(MOP_PayTm_Mobile$MOBILE))
MOP_data[MOBILE %in% MOP_PayTm_Mobile$MOBILE ,.(length(unique(MOBILE))),by=TENDER_DESC_AGG][order(-V1)]

#######################################  Mobikwik Analysis #############################


MOP_Mobikwik_TKT <- MOP_data[TENDER_DESC_AGG == "Mobikwik", .(MOB_TKT = unique(MOB_TKT))]
length(unique(MOP_Mobikwik_TKT$MOB_TKT))

MOP_data[MOB_TKT %in% MOP_Mobikwik_TKT$MOB_TKT ,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]


#### for MOBILE
MOP_Mobikwik_Mobile <- MOP_data[TENDER_DESC_AGG == "Mobikwik", .(MOBILE = unique(MOBILE))]
length(unique(MOP_Mobikwik_Mobile$MOBILE))

MOP_data[MOBILE %in% MOP_Mobikwik_Mobile$MOBILE ,.(length(unique(MOBILE))),by=TENDER_DESC_AGG][order(-V1)]


#######################################  Jio Wallet Analysis #############################


MOP_Jio_TKT <- MOP_data[TENDER_DESC_AGG == "Jio Wallet", .(MOB_TKT = unique(MOB_TKT))]
length(unique(MOP_Jio_TKT$MOB_TKT))

MOP_data[MOB_TKT %in% MOP_Jio_TKT$MOB_TKT ,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]


#### for MOBILE
MOP_Jio_Mobile <- MOP_data[TENDER_DESC_AGG == "Jio Wallet", .(MOBILE = unique(MOBILE))]
length(unique(MOP_Jio_Mobile$MOBILE))

MOP_data[MOBILE %in% MOP_Jio_Mobile$MOBILE ,.(length(unique(MOBILE))),by=TENDER_DESC_AGG][order(-V1)]





#######################################               OVERALL               #########################################

#### TENDER DESC
MOP_data[,.(length(unique(MOB_TKT))),by=TENDER_DESC ][order(-V1)]
MOP_data[,.(length(unique(MOBILE))),by=TENDER_DESC ][order(-V1)]
MOP_data[,.(sum(MEDIA_AMOUNT)),by=TENDER_DESC  ][order(-V1)]

### TENDER DESC AGG
MOP_data[,.(sum(MEDIA_AMOUNT)),by=TENDER_DESC_AGG  ][order(-V1)]
MOP_data[,.(length(unique(MOBILE))),by=TENDER_DESC_AGG ][order(-V1)]
MOP_data[,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG  ][order(-V1)]

## DISTINCT TICKETS
MOP_Mobilewise_Count[,.(length(unique(MOBILE))),by=DIS_MOP_Overall][order(-V1)]

############# MONTHWISE ANALYSIS ######################
#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data,month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)

#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data,month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)


#################################################        Single Mode    ###################################################################
#MOBILE
MOP_data[MOBILE %in% MOP_SM$MOBILE,.(length(unique(MOBILE))),by=TENDER_DESC_AGG][order(-V1)]
#MOBTKT
MOP_data[MOBILE %in% MOP_SM$MOBILE,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]


############# MONTHWISE ANALYSIS ######################
#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SM$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)

#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SM$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)


############################################     Twin Mode    ############################################

### Combinations
MOP_Mobilewise_TM_prop[MOBILE %in% MOP_TM$MOBILE,.N,by=TAG][order(-N)]

#MOBTKT
MOP_data[MOBILE %in% MOP_TM$MOBILE,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_TM$MOBILE,.N,by = 'Dominant_Mode']

############# MONTHWISE ANALYSIS ######################
#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_TM$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_TM$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)



######################################################### Regular Multiple Dominant Mode  ##########################################################

#MOBTKT
MOP_data[MOBILE %in% MOP_RMDM$MOBILE,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]


##################### combination of MOP aggregated 
LEV_SUMM <- MOP_data[ (MOBILE %in% MOP_RMDM$MOBILE & TENDER_DESC_AGG != "Others" & TENDER_DESC_AGG != "Others"  ), ###& TENDER_DESC_AGG != "Others"
                      list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                           ,Dis_TKT = length(unique(MOB_TKT))
                      ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"Combination_RMDM.csv")


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_RMDM$MOBILE,.N,by = 'Dominant_Mode'][order(-N)]


############# MONTHWISE ANALYSIS ######################
#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_RMDM$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_RMDM$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)



########################################################### Split Single  ##########################################################

MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

#MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE,.(length(unique(MOBILE))),by=TENDER_DESC_AGG][order(-V1)]

##################### combination of MOP aggregated 
LEV_SUMM <- MOP_data[ (MOBILE %in% MOP_SPLIT_SINGLE$MOBILE & TENDER_DESC_AGG != "Others" ), ##& TENDER_DESC_AGG != "Others"
                      list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                           ,Dis_TKT = length(unique(MOB_TKT))
                      ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"Combination_Split_Single.csv")


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE,.N,by = 'Dominant_Mode'][order(-N)]


############# MONTHWISE ANALYSIS ######################
#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)



#################################################### Split MULTIPLE #####################################################

MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

##################### combination of MOP aggregated 
LEV_SUMM <- MOP_data[ (MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE & TENDER_DESC_AGG != "Others"  ), #& TENDER_DESC_AGG != "Others"
                      list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                           ,Dis_TKT = length(unique(MOB_TKT))
                      ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"Combination_Split_Multiple.csv")


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE,.N,by = 'Dominant_Mode'][order(-N)]



############# MONTHWISE ANALYSIS ######################
#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)




##############################################################  Last Purchase   #############################################################

##################################################  SPLIT SINGLE ######################################


## LAST PURCHASE REPEAT


MOP_data[MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

##################### combination of MOP aggregated 
LEV_SUMM <- MOP_data[ (MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE & TENDER_DESC_AGG != "Others"  ), #& TENDER_DESC_AGG != "Others"
                      list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                           ,Dis_TKT = length(unique(MOB_TKT))
                      ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"Combination_Split_SINGLE_LMR.csv")


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE,.N,by = 'Dominant_Mode'][order(-N)]



############# MONTHWISE ANALYSIS ######################
#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)


############# MOP Combinations on Last day
Sys.time()
First <- MOP_data[MOP_data[, .I[ substr(MOB_TKT,1,19) == max(substr(MOB_TKT,1,19))], 
             by=MOBILE]$V1][,.(MOBILE,TENDER_DESC_AGG,MOB_TKT)][order(MOBILE)] 


LEV_SUMM <- MOP_data[ (MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE)][ MOB_TKT %in% First$MOB_TKT , #& TENDER_DESC_AGG != "Others",
                                                                  list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                                                                       ,Dis_TKT = length(unique(MOB_TKT))
                                                                  ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"SPLIT_SINGLE_Combination_Last_Transation.csv")

Sys.time()


#### NO LAST PURCHASE REPEAT

MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE][!(MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE)
                                              ,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

##################### combination of MOP aggregated 


LEV_SUMM <- MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE][!(MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE) & TENDER_DESC_AGG != "Others"
                                                          ,list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                                                                ,Dis_TKT = length(unique(MOB_TKT))
                                                          ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"Combination_SPLIT_SINGLE_NLMR.csv")


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE][!(MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE)
                                                         ,.N,by = 'Dominant_Mode'][order(-N)]


##### Monthwise Distribution
## MOB_TKT
dcast(MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE][!(MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE)],
      month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

## MOBILE
dcast(MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE][!(MOBILE %in% MOP_SPLIT_SINGLE_LMR$MOBILE)],
      month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)





################################################# SPLIT MULTIPLE ##########################################

## LAST PURCHASE REPEAT


MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

##################### combination of MOP aggregated 
LEV_SUMM <- MOP_data[ (MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE & TENDER_DESC_AGG != "Others"  ), #& TENDER_DESC_AGG != "Others"
                      list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                           ,Dis_TKT = length(unique(MOB_TKT))
                      ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"Combination_Split_Multiple_LMR.csv")


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE,.N,by = 'Dominant_Mode'][order(-N)]



############# MONTHWISE ANALYSIS ######################
#### MOB_TKT
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

#### Mobile
fun.unique.cnt <- function(x) {length(unique(x))}
dcast(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE],month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)


############# MOP Combinations on Last day

LEV_SUMM <- MOP_data[ (MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE)][ MOB_TKT %in% First$MOB_TKT, ### & TENDER_DESC_AGG != "Others",
                                                                    list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                                                                         ,Dis_TKT = length(unique(MOB_TKT))
                                                                    ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"SPLIT_MULTIPLE_Combination_Last_Transation.csv")



#### NO LAST PURCHASE REPEAT

MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE][!(MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE)
                                                ,.(length(unique(MOB_TKT))),by=TENDER_DESC_AGG][order(-V1)]

##################### combination of MOP aggregated 
LEV_SUMM <- MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE][!(MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE) & TENDER_DESC_AGG != "Others"
                      ,list(con_levls = paste(list(unique(TENDER_DESC_AGG)),1,sep = "-"),SALE = sum(MEDIA_AMOUNT)
                           ,Dis_TKT = length(unique(MOB_TKT))
                      ),by= MOBILE]
dim(LEV_SUMM)
head(LEV_SUMM)
COMB_FERQ <- LEV_SUMM[,list(CUST_CNT = length(unique(MOBILE)),SALE = sum(SALE),TKT = sum(Dis_TKT)),by =list(con_levls)] 
head(COMB_FERQ)

write.csv(COMB_FERQ,"Combination_SPLIT_MULTIPLE_NLMR.csv")


##### Dominant Mode

MOP_Mobilewise_Prop[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE][!(MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE)
                                                            ,.N,by = 'Dominant_Mode'][order(-N)]


##### Monthwise Distribution
## MOB_TKT
dcast(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE][!(MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE)],
      month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOB_TKT', fun = fun.unique.cnt)

##MOBILE
## MOB_TKT
dcast(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE][!(MOBILE %in% MOP_SPLIT_MULTIPLE_LMR$MOBILE)],
      month(TRANS_DATE)~TENDER_DESC_AGG, value.var = 'MOBILE', fun = fun.unique.cnt)





####################################################################### end ############################################################



Min_Max_Date[ ,MOB_TKT := NULL]

MOP_data[substr(MOB_TKT,1,19) %in% Min_Max_Date$MAX1_DATE]





##SPLIT SINGLE LAST MOP Repeat 

dim(MOP_SPLIT_SINGLE)
head(MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE])


Sys.time()
##### SPLIT SINGLE
x<- MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE]

##### maximum date 
First <- x[x[, .I[ substr(MOB_TKT,1,19) == max(substr(MOB_TKT,1,19))], by=MOBILE]$V1][,.(MOBILE,TENDER_DESC_AGG,MOB_TKT)][order(MOBILE)] 
First[,MOB_TENDER := paste(MOBILE,TENDER_DESC_AGG)]
###second max date 

Second <- x[x[, .I[ substr(MOB_TKT,1,19) == sort(unique(substr(MOB_TKT,1,19)),decreasing = TRUE)[2]], by=MOBILE]$V1][,.(MOBILE,TENDER_DESC_AGG,MOB_TKT)][order(MOBILE)] 
Second[,MOB_TENDER := paste(MOBILE,TENDER_DESC_AGG)]

Sys.time()

MOP_SPLIT_SINGLE_LMR <-First[,.(sum(MOB_TENDER %in% Second$MOB_TENDER),
              Total_MOP = length(unique(TENDER_DESC_AGG))), 
           by = 'MOBILE']

Sys.time()



########## SPLIT MULTIPLE 
x<- MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE]

x<- MOP_data[MOBILE %in%  c("7000000000", "7000013434", "7000025555", "7000028032" ,"7000034522", "7000034610",
                            "7337735017", "9448044400", "9010897776", "9916075011" ,"9449342121" ,"9448756911","9671168676",'7000112599')]
##### maximum date 
First <- x[x[, .I[ substr(MOB_TKT,1,19) == max(substr(MOB_TKT,1,19))], by=MOBILE]$V1][,.(MOBILE,TENDER_DESC_AGG,MOB_TKT)][order(MOBILE)] 
First[,MOB_TENDER := paste(MOBILE,TENDER_DESC_AGG)]
###second max date 

Second <- x[x[, .I[ substr(MOB_TKT,1,19) == sort(unique(substr(MOB_TKT,1,19)),decreasing = TRUE)[2]], by=MOBILE]$V1][,.(MOBILE,TENDER_DESC_AGG,MOB_TKT)][order(MOBILE)] 
Second[,MOB_TENDER := paste(MOBILE,TENDER_DESC_AGG)]

Sys.time()

Common <-First[,.(length(intersect(MOB_TENDER , Second$MOB_TENDER)), 
              Total_MOP = length(unique(TENDER_DESC_AGG))), by = 'MOBILE']

Sys.time()




#MOP_Data_1 <- head(MOP_data,1000)
#MOP_Data_1 <- MOP_data[MOBILE %in% c("7337735017", "9448044400", "9010897776", "9916075011" ,"9449342121" ,"9448756911","9671168676")][order(MOBILE)]
Sys.time()
MOP_Data_1 <- MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE]
library(data.table)
setDT(MOP_Data_1)
library(lubridate)
#MOP_Data_1[,TRANS_DATE := as_date(TRANS_DATE)]
Sys.time()
MOP_Data_1 <- unique(MOP_Data_1[,list(MOBILE, TRANS_DATE = substr(MOB_TKT,1,19) , TENDER_DESC)]) ##=substr(MOB_TKT,1,19)

Sys.time()

Min_Max_Date <- MOP_Data_1[, list(MAX1_DATE = max(TRANS_DATE),
                                  MAX2_DATE = unique(TRANS_DATE[order(TRANS_DATE, decreasing = TRUE)])[2], 
                                  MIN1_DATE = min(TRANS_DATE),
                                  MIN2_DATE = unique(TRANS_DATE[order(TRANS_DATE)])[2]),
                           by = list(MOBILE)]
Min_Max_Date <- unique(Min_Max_Date)

Sys.time()
All_Cust <- merge(Min_Max_Date, MOP_Data_1, by = c('MOBILE'), all.y = TRUE)

setkey(All_Cust,'NULL')

Sys.time()

All_Cust_MOP <- unique(All_Cust[, list(MOBILE, 
                                       TENDER_DESC_MAX1 = ifelse(MAX1_DATE == TRANS_DATE, TENDER_DESC, NA),
                                       TENDER_DESC_MAX2 = ifelse(MAX2_DATE == TRANS_DATE, TENDER_DESC, NA),
                                       TENDER_DESC_MIN1 = ifelse(MIN1_DATE == TRANS_DATE, TENDER_DESC, NA),
                                       TENDER_DESC_MIN2 = ifelse(MIN2_DATE == TRANS_DATE, TENDER_DESC, NA))])

All_Cust_MOP <- All_Cust_MOP[!(is.na(TENDER_DESC_MAX1) & is.na(TENDER_DESC_MAX2) & is.na(TENDER_DESC_MIN1) & is.na(TENDER_DESC_MIN2))]

Sys.time()

All_Cust_MOP_Agg <- merge(
                          All_Cust_MOP[, .(CNT_MAX1 = ifelse(!is.na(TENDER_DESC_MAX1),TENDER_DESC_MAX1, '0'),
                           CNT_MAX2 = ifelse(!is.na(TENDER_DESC_MAX2), TENDER_DESC_MAX2, '0')), 
                           by = .(MOBILE)][,.(CNT_MAX1 = length(unique(CNT_MAX1)) - 1,
                                      CNT_MAX2 = length(unique(CNT_MAX2)) - 1),
                                   by = .(MOBILE)] ,
                  All_Cust_MOP[, .(CT_MAX_1 = TENDER_DESC_MAX1[order(TENDER_DESC_MAX1)],
                 CT_MAX_2 = TENDER_DESC_MAX2[order(TENDER_DESC_MAX2)]),
                   by = .(MOBILE)][CT_MAX_1 == CT_MAX_2 & !is.na(CT_MAX_1) & 
                               !is.na(CT_MAX_2)][,.(COM_TD_MAX = length(CT_MAX_1)),
                                                 by = .(MOBILE)]
                 ,by = 'MOBILE', all.x = TRUE)

All_Cust_MOP_Agg[is.na(COM_TD_MAX)]$COM_TD_MAX <- 0
Sys.time()

All_Cust_MOP_1 <- All_Cust_MOP[ MOBILE %in% '7000013434']
All_Cust_MOP_Common <- All_Cust_MOP[, .(CT_MAX_1 = TENDER_DESC_MAX1[order(TENDER_DESC_MAX1)],
                                        CT_MAX_2 = TENDER_DESC_MAX2[order(TENDER_DESC_MAX2)]),
                                    by = .(MOBILE)][CT_MAX_1 == CT_MAX_2 & !is.na(CT_MAX_1) & 
                                                      !is.na(CT_MAX_2)][,.(COM_TD_MAX = length(CT_MAX_1)),
                                                                        by = .(MOBILE)]
dim(All_Cust_MOP_Common)
dim(All_Cust_MOP_Agg)
 
All_Cust_MOP_Agg <- merge(All_Cust_MOP_Agg, All_Cust_MOP_Common, by = 'MOBILE')

Sys.time()

#### end
All_Cust_MOP_1 <- All_Cust_MOP[MOBILE %in% head(unique(All_Cust_MOP$MOBILE))]

Sys.time()
All_Cust_MOP_Common <- All_Cust_MOP[, .(CT_MAX_1 = TENDER_DESC_MAX1[order(TENDER_DESC_MAX1)],
                                        CT_MAX_2 = TENDER_DESC_MAX2[order(TENDER_DESC_MAX2)]),
                                    by = .(MOBILE)][CT_MAX_1 == CT_MAX_2 & !is.na(CT_MAX_1) & 
                                                      !is.na(CT_MAX_2)][,.(COM_TD_MAX = length(MOBILE)),
                                                                        by = .(MOBILE)]
Sys.time()





Reduce(intersect, list(a,b,c))



All_Cust_MOP_Common<- All_Cust_MOP[TENDER_DESC_MAX1 %in% intersect(TENDER_DESC_MAX1, TENDER_DESC_MAX2) & 
                                     !is.na(TENDER_DESC_MAX1) | 
                                     !is.na(TENDER_DESC_MAX2),.(TENDER_DESC_MAX1, TENDER_DESC_MAX2),
                                   by = .(MOBILE)][TENDER_DESC_MAX1 %in% intersect(TENDER_DESC_MAX1, TENDER_DESC_MAX2) 
                                                   & !is.na(TENDER_DESC_MAX1), 
                                                   .(COM_TEN_MAX = length(unique(TENDER_DESC_MAX1))), 
                                                   by = MOBILE]
Sys.time()


##### split multiple proportion
dim(MOP_SPLIT_MULTIPLE)
head(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE & MOBILE =="9916075011"])

MOP_data[MOBILE =="9916075011",.(sum(MEDIA_AMOUNT))]

##### Dcast wrt Tender_Desc_Agg 

MOP_SPLIT_MULTIPLE_dcast <- dcast(MOP_data[MOBILE %in% MOP_SPLIT_MULTIPLE$MOBILE],
                                  MOBILE~TENDER_DESC_AGG,fun=sum,value.var="MEDIA_AMOUNT")

MOP_SPLIT_MULTIPLE_dcast <- merge(MOP_SPLIT_MULTIPLE_dcast,MOP_Mobilewise_Count[,.(MOBILE,MEDIA_AMOUNT)],by= "MOBILE",all.x= TRUE)

###### Tender_Desc_Agg wise Proportion

cols <- names(MOP_SPLIT_MULTIPLE_dcast)[c(2:9)]
MOP_SPLIT_MULTIPLE_Prop <- MOP_SPLIT_MULTIPLE_dcast[,sapply(.SD, function(x) round(x/MOP_SPLIT_MULTIPLE_dcast$MEDIA_AMOUNT*100,2)), 
                                                    .SDcols = cols]

MOP_SPLIT_MULTIPLE_Prop <- data.table(MOP_SPLIT_MULTIPLE_Prop)
MOP_SPLIT_MULTIPLE_Prop[,`:=` (Max_MOP_Amount= apply(MOP_SPLIT_MULTIPLE_Prop,1,max),
                             Dominant_Mode = data.table(colnames(MOP_SPLIT_MULTIPLE_Prop)[apply(MOP_SPLIT_MULTIPLE_Prop,1,which.max)]))]



MOP_SPLIT_MULTIPLE_MaxProp$Dominant_Mode<- data.table(colnames(MOP_SPLIT_MULTIPLE_Prop)[apply(MOP_SPLIT_MULTIPLE_Prop,1,which.max)])


MOP_SPLIT_MULTIPLE_Prop <- cbind.data.frame(MOP_SPLIT_MULTIPLE_Prop,Maximum_MOP = MOP_SPLIT_MULTIPLE_MaxProp$V1)

MOP_SPLIT_MULTIPLE_Prop <- cbind.data.frame(MOBILE = MOP_SPLIT_MULTIPLE_dcast$MOBILE,MOP_SPLIT_MULTIPLE_Prop)

MOP_SPLIT_MULTIPLE_Prop[, .N ,by = 'Maximum_MOP'][order(-N)]
  


  



############################################### extra 





x=(MOP_data[MOBILE =="9916075011"])
x[,.(unique(TENDER_DESC_AGG)),by= "MOBILE"][order(MOBILE)]
table(x$MOBILE,x$TENDER_DESC_AGG)

x[TENDER_DESC_AGG == "PayTm",.(max(TRANS_DATE)),by = 'MOBILE']



x_single <- MOP_MOBTKTwise_Count[DISTINCT_MOP ==1,.(MOBILE = unique(MOBILE))]

x_Multiple <- MOP_MOBTKTwise_Count[DISTINCT_MOP > 1,.(MOBILE = unique(MOBILE))]

x_not_common <- x_single[!(MOBILE %in% intersect(x_single$MOBILE,x_Multiple$MOBILE))]

length(intersect(x_not_common,MOP_Drifters))



MOP_last_purchase <- MOP_data_rm_loyalDriftDfsd[,.(MOBILE=unique(MOBILE))]

MOP_last_purchase_Agg <-MOP_data_rm_loyalDriftDfsd[,.(Tot_Tickets =length(unique(MOB_TKT)),
                                              TOT_MOP = length(unique(TENDER_DESC_AGG)), 
                                              Sales = sum(MEDIA_AMOUNT)
                                              )
                                              ,by='MOBILE']
############ Most recent

MOP_most_recent_agg  <- MOP_data_rm_loyalDriftDfsd[,.(MOB_TKT = max((MOB_TKT))),by= "MOBILE"]
MOP_most_recent_agg <- merge(MOP_most_recent_agg,MOP_data_rm_loyalDriftDfsd[,.(MOB_TKT)],
                            by="MOB_TKT",all.x=TRUE) 

MOP_mostrecent <- MOP_data[(MOB_TKT %in% MOP_most_recent_agg$MOB_TKT),.(MOBILE,MOB_TKT,TENDER_DESC_AGG)]
MOP_mostrecent[,MOB_MOP := paste0(MOBILE,TENDER_DESC_AGG) ]



MOP_mostrecent[,random := 1]
MOP_mostrecent$random <-
MOP_mostrecent_dcast <- dcast(MOP_mostrecent,MOBILE~TENDER_DESC_AGG,fun=sum,variable.names ="random" )

MOP_mostrecent_dcast[,`:=`(CASH = ifelse(CASH == 0,0,"CASH"),
         CARD = ifelse(CARD == 0,0,"CARD"),
         PayTm= ifelse(PayTm == 0,0,"PayTm"),
         Online_EFT = ifelse(Online_EFT == 0,0,"Online_EFT"),
         Others= ifelse(Others == 0,0,"Others"),
         `Sodexho/ACOR`= ifelse(`Sodexho/ACOR` == 0,0,"`Sodexho/ACOR`"),
         `Jio Wallet`= ifelse(`Jio Wallet` == 0,0,"`Jio Wallet`"),
         Mobikwik= ifelse(Mobikwik == 0,0,"Mobikwik"))]

MOP_rm_mostrecent <- MOP_data_rm_loyalDriftDfsd[!(MOB_TKT %in% MOP_most_recent_agg$MOB_TKT)]


## Second most recent 

MOP_second_recent_agg <- MOP_rm_mostrecent[,.(MOB_TKT = max((MOB_TKT))),by= "MOBILE"]
MOP_second_recent_agg <- merge(MOP_second_recent_agg,MOP_rm_mostrecent[,.(MOB_TKT)],
                             by= "MOB_TKT",all.x=TRUE) 

MOP_secondrecent <- MOP_data[(MOB_TKT %in% MOP_second_recent_agg$MOB_TKT),.(MOBILE,MOB_TKT,TENDER_DESC_AGG)]
MOP_secondrecent[,MOB_MOP := paste0(MOBILE,TENDER_DESC_AGG) ]



MOP_Last_Purchase_tot <- MOP_mostrecent[MOB_MOP %in% intersect(MOP_mostrecent$MOB_MOP, MOP_secondrecent$MOB_MOP),
                                     .(MOBILE,TENDER_DESC_AGG)]

MOP_Last_Purchase_Agg <-MOP_Last_Purchase_tot[,.(unique(TENDER_DESC_AGG)), by = "MOBILE"][order(MOBILE)]

MOP_Last_Purchase <- MOP_Last_Purchase_Agg[,.(MOBILE)]



x <- MOP_MOBTKTwise_Count[DISTINCT_MOP == 1  & DIS_MOP_Overall > 1]

######### Checking for ###########

x1 <- head(MOP_mostrecent[order(MOBILE)],500)
x2 <-head(MOP_secondrecent[order(MOBILE)],500)

x3 <- x1[,.(if(TENDER_DESC_AGG %in% x2$TENDER_DESC_AGG){
  length(TENDER_DESC_AGG)
  }
  ),by = MOBILE]

x3 <-x1[TT %in% intersect(x1$TT, x2$TT)]

x4 <- dcast(x1,MOBILE~TENDER_DESC_AGG,fun=length,variable.names = "TENDER_DESC_AGG")

x4[,`:=`(CASH = ifelse(CASH == 0,0,"CASH"),
         CARD = ifelse(CARD == 0,0,"CARD"),
         PayTm= ifelse(PayTm == 0,0,"PayTm"),
         Online_EFT = ifelse(Online_EFT == 0,0,"Online_EFT"),
         Others= ifelse(Others == 0,0,"Others"),
         `Sodexho/ACOR`= ifelse(`Sodexho/ACOR` == 0,0,"`Sodexho/ACOR`"),
        `Jio Wallet`= ifelse(`Jio Wallet` == 0,0,"`Jio Wallet`"),
        Mobikwik= ifelse(Mobikwik == 0,0,"Mobikwik"))]



x1[, TENDER_DESC_AGG_NUM := ifelse(
  TENDER_DESC == "CASH","CASH",ifelse(
    TENDER_DESC == "PayTm","PayTm",ifelse(
      TENDER_DESC == "Online EFT","Online_EFT",ifelse(
        TENDER_DESC == "DR/CR CARD","CARD",ifelse(
          TENDER_DESC %in% c("Jio Wallet ","Offline Jio Money"),"Jio Wallet ",ifelse(
            TENDER_DESC == "Mobikwik","Mobikwik",ifelse(
              TENDER_DESC %in% c("SODEXHO MEAL","Sodexo Meal Card Number",
                                 "Sodexho Card","ACOR/TICKET MEAL","Accord Meal Cards"),"Sodexho/ACOR","Others")))))))]


############################## Start from here #############

x = MOP_data[MOBILE %in% c("7337735017", "9448044400", "9010897776", "9916075011" ,"9449342121" ,"9448756911","9671168676")]
x_agg <- x[,.( Max_Date = max(substr(MOB_TKT,1,19))),, by = 'MOBILE'] ## -(substr(MOB_TKT,1,19)
x = merge(x,x_agg, by = 'MOBILE', all.x = TRUE)   

x <-  MOP_data[MOBILE %in% c("9671168676","9252484022","9886081305","9717040001",
                             "7013252575","7738034534","8074023778","9252484022","9717040001","9886081305")]

#x<- MOP_data[MOBILE %in% MOP_SPLIT_SINGLE$MOBILE]


##### maximum date 
First <- MOP_data[MOP_data[, .I[ substr(MOB_TKT,1,19) == max(substr(MOB_TKT,1,19))], by=MOBILE]$V1][,.(MOBILE,TENDER_DESC_AGG,MOB_TKT)][order(MOBILE)] 
First[,MOB_TENDER := paste(MOBILE,TENDER_DESC_AGG)]
###second max date 

Second <- x[x[, .I[ substr(MOB_TKT,1,19) == sort(unique(substr(MOB_TKT,1,19)),decreasing = TRUE)[2]], by=MOBILE]$V1][,.(MOBILE,TENDER_DESC_AGG,MOB_TKT)][order(MOBILE)] 
Second[,MOB_TENDER := paste(MOBILE,TENDER_DESC_AGG)]

Sys.time()
x1 <-First[,.(length(intersect(MOB_TENDER , Second$MOB_TENDER)), 
         Total_MOP = length(unique(TENDER_DESC_AGG))), by = 'MOBILE']


x1 <-First[,.(sum(MOB_TENDER %in% Second$MOB_TENDER),
              Total_MOP = length(unique(TENDER_DESC_AGG))), 
              by = 'MOBILE']

Sys.time()



function(x) sort(x, decreasing=T)[2]


Reduce(intersect, list(a,b,c))

MOP_Split_Recent <- aggregate(x,by=list(x$TRANS_DATE),max)


x = MOP_Split_Agg[Tot_Tickets==2 & TOT_MOP==2,.(MOBILE)]
x = MOP_Split_Agg[Tot_Tickets == TOT_MOP &  TOT_MOP !=2,.(MOBILE)]


head(MOP_data_rm_loyalDriftDfsd[ MOBILE %in% x$MOBILE][order(MOBILE,)],50)

head(x[duplicated(x$MOBILE==TRUE)],50)


x= head(MOP_data, 500)
head(x[with(x, order(MOBILE, TRANS_DATE))])




x_agg_most_recent  <- x[,.(TKT = max((TKT))),by= "MOBILE"]
x_agg_most_recent <-merge(x_agg_most_recent,x[,.(MOBILE,TKT,MOB_TKT)],by=(c("MOBILE","TKT"))) 
x_mostrecent <-x[(MOB_TKT %in% x_agg_most_recent$MOB_TKT)]

x_rm_mostrecent <-x[!(MOB_TKT %in% x_agg_most_recent$MOB_TKT)]



x_agg_secondrecent <-x_rm_mostrecent[,.(TKT = max((TKT))),by= "MOBILE"]
x_agg_secondrecent <-merge(x_agg_secondrecent,x_rm_mostrecent[,.(MOBILE,TKT,MOB_TKT)],
                           by=(c("MOBILE","TKT"))) 

x_secondrecent <-x_rm_mostrecent[(MOB_TKT %in% x_agg_secondrecent$MOB_TKT)]












dim(MOP_Loyal)
dim(MOP_Drifters)
dim(MOP_Diffused)

x <- MOP_data_rm_loyalDriftDfsd[,.(Count_MOP =length(unique(TENDER_DESC_AGG))),by="MOBILE"] 
x[,.N,Count_MOP][order(Count_MOP)]


xz <- MOP_data_rm_loyalDriftDfsd[,.(Tot_tkt = length(unique(MOB_TKT)), total_mop = length(unique(TENDER_DESC_AGG))),by = MOBILE]



############# MONTHWISE ANALYSIS ######################

#############  JUNE  ###############

MOP_June <- MOP_data[as.Date(TRANS_DATE) >='2017/06/01' & as.Date(TRANS_DATE) <= '2017/06/30',
                     .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]

############ JULY ############

MOP_July <- MOP_data[as.Date(TRANS_DATE) >='2017/07/01' & as.Date(TRANS_DATE) <= '2017/07/31',
                     .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]

############ AUGUST ############

MOP_Aug <- MOP_data[as.Date(TRANS_DATE) >='2017/08/01' & as.Date(TRANS_DATE) <= '2017/08/31',
                    .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]


############ SEPTEMBER ############

MOP_Sep <- MOP_data[as.Date(TRANS_DATE) >='2017/09/01' & as.Date(TRANS_DATE) <= '2017/09/30',
                    .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]


############ OCTOBER ############

MOP_Oct <- MOP_data[as.Date(TRANS_DATE) >='2017/10/01' & as.Date(TRANS_DATE) <= '2017/10/31',
                    .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]


############ NOVEMBER ############

MOP_Nov <- MOP_data[as.Date(TRANS_DATE) >='2017/11/01' & as.Date(TRANS_DATE) <= '2017/11/30',
                    .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]


############ DECEMBER ############

MOP_Dec <- MOP_data[as.Date(TRANS_DATE) >='2017/12/01' & as.Date(TRANS_DATE) <= '2017/12/31',
                    .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]


############ JAN18 ############

MOP_Jan18 <- MOP_data[as.Date(TRANS_DATE) >='2018/01/01' & as.Date(TRANS_DATE) <= '2018/01/31',
                      .(SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC][order(-SALES)]













##### Based on Number of MOP used  
MOP_Distinct <-MOP_data[,.(MOBILE,TENDER_DESC_AGG,MEDIA_AMOUNT)] 

MOP_Distinct <- merge(MOP_Distinct,MOP_Mobilewise_Count[,.(MOBILE,DISTINCT_MOP)],by = "MOBILE",all.x=TRUE)

### To get Count(Transactions) wrt MOP
MOP_Distinct[,.N,by=DISTINCT_MOP][order(DISTINCT_MOP)]

MOP_1 <- MOP_Distinct[DISTINCT_MOP==1,.(COUNT=length(unique(MOBILE)),SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC_AGG][order(-COUNT)]
MOP_2 <- MOP_Distinct[DISTINCT_MOP==2,.(COUNT=length(unique(MOBILE)),SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC_AGG][order(-COUNT)]
MOP_3 <- MOP_Distinct[DISTINCT_MOP==3,.(COUNT=length(unique(MOBILE)),SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC_AGG][order(-COUNT)]
MOP_4 <- MOP_Distinct[DISTINCT_MOP==4,.(COUNT=length(unique(MOBILE)),SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC_AGG][order(-COUNT)]
MOP_5 <- MOP_Distinct[DISTINCT_MOP==5,.(COUNT=length(unique(MOBILE)),SALES=sum(MEDIA_AMOUNT)),by=TENDER_DESC_AGG][order(-COUNT)]







MOP_data[,.(SALES= sum(MEDIA_AMOUNT)),by=Tender_Desc_grp1][order(-SALES)]

#################### Adding Mobile Column to MOP_Mobilewise_Prop

MOP_Mobilewise_Prop <- cbind.data.frame(MOBILE=MOP_Mobilewise$MOBILE,MOP_Mobilewise_Prop)

############# Tagging

MOP_Mobilewise_Prop$TAG <- ifelse(MOP_Mobilewise_Prop$CASH != 0 & 
                                    MOP_Mobilewise_Prop$CARD==MOP_Mobilewise_Prop$CASH &
                                    # MOP_Mobilewise_Prop$CASH==MOP_Mobilewise_Prop$Online_EFT &
                                      MOP_Mobilewise_Prop$Online_EFT==MOP_Mobilewise_Prop$CASH,1,0)


  ############################################################################
 ###R&D

#### Number of MOP used customerwise

head(MOP_data)
MOP_data_TenderDescwise <-MOP_data[,.(MOBILE,TENDER_DESC_AGG)]

MOP_data_TenderDescwise_Tag<- MOP_data_TenderDescwise[,.(MOBILE,CASH =ifelse(TENDER_DESC_AGG =="CASH",1,0),CARD =ifelse(TENDER_DESC_AGG=="CARD",1,0),
                               Jio_Wallet =ifelse(TENDER_DESC_AGG=="Jio Wallet ",1,0),Mobikwik =ifelse(TENDER_DESC_AGG== "Mobikwik",1,0),
                               Online_EFT = ifelse(TENDER_DESC_AGG=="Online_EFT",1,0),PayTm =ifelse(TENDER_DESC_AGG=="PayTm",1,0),
                               Sodexho_ACOR =ifelse(TENDER_DESC_AGG=="Sodexho/ACOR",1,0),Others =ifelse(TENDER_DESC_AGG=="Others",1,0)
                               )]


MOP_data_TenderDescwise_Tag_Agg <-MOP_data_TenderDescwise_Tag[,.(CASH =sum(CASH),CARD =sum(CARD),
                                                                 Jio_Wallet =sum(Jio_Wallet),Mobikwik =sum(Mobikwik),
                                                                 Online_EFT = sum(Online_EFT),PayTm =sum(PayTm),
                                                                 Sodexho_ACOR =sum(Sodexho_ACOR),Others =sum(Others)),
                                                              by= MOBILE]
####TWO EQUAL MOP USERS


x <-t(MOP_data_TenderDescwise_Tag_Agg[,.(
TWO_CASH_CARD = sum(ifelse(CASH != 0  & CASH==CARD &  Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CASH_Online_EFT = sum(ifelse(CASH != 0 & CASH==Online_EFT & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0  ,1,0)),
TWO_CASH_Jio_Wallet = sum(ifelse(CASH != 0 & CASH== Jio_Wallet &  CARD=0  & Mobikwik=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_CASH_Mobikwik = sum(ifelse(CASH != 0 & CASH== Mobikwik &  CARD=0 & Jio_Wallet=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_CASH_PayTm = sum(ifelse(CASH != 0 & CASH== PayTm & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0  & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_CASH_Sodexho_ACOR = sum(ifelse(CASH != 0 & CASH== Sodexho_ACOR & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0  & Others=0 ,1,0)),
TWO_CASH_Others = sum(ifelse(CASH != 0 & CASH== Others & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 ,1,0)),

TWO_CARD_Jio_Wallet = sum(ifelse(CARD != 0 & CARD== Jio_Wallet & CASH=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_CARD_Mobikwik = sum(ifelse(CARD != 0 & CARD== Mobikwik & CASH=0  & Jio_Wallet=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_CARD_Online_EFT = sum(ifelse(CARD != 0 & CARD== Online_EFT & CASH=0  & Jio_Wallet=0 & Mobikwik=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_CARD_PayTm = sum(ifelse(CARD != 0 & CARD== PayTm & CASH=0  & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_CARD_Sodexho_ACOR = sum(ifelse(CARD != 0 & CARD== Sodexho_ACOR & CASH=0  & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0 & Others=0 ,1,0)),
TWO_CARD_Others = sum(ifelse(CARD != 0 & CARD== Others & CASH=0  & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 ,1,0)),

TWO_PayTm_Jio_Wallet = sum(ifelse(PayTm != 0 & PayTm== Jio_Wallet & CASH=0 & CARD=0 & Mobikwik=0 & Online_EFT=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_PayTm_Mobikwik = sum(ifelse(PayTm != 0 & PayTm== Mobikwik & CASH=0 & CARD=0 & Jio_Wallet=0 & Online_EFT=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_PayTm_Online_EFT = sum(ifelse(PayTm != 0 & PayTm== Online_EFT & CASH=0 & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_PayTm_Sodexho_ACOR = sum(ifelse(PayTm != 0 & PayTm== Sodexho_ACOR & CASH=0 & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & Others=0 ,1,0)),
TWO_PayTm_Others = sum(ifelse(PayTm != 0 & PayTm== Others & CASH=0 & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & Sodexho_ACOR=0 ,1,0)),

TWO_Jio_Wallet_Others = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Others & CASH=0 & CARD=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 ,1,0)),
TWO_Jio_Wallet_Mobikwik = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Mobikwik & CASH=0 & CARD=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_Jio_Wallet_Online_EFT = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Online_EFT & CASH=0 & CARD=0 & Mobikwik=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),
TWO_Jio_Wallet_Sodexho_ACOR = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Sodexho_ACOR & CASH=0 & CARD=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0 & Others=0 ,1,0)),

TWO_Online_EFT_Sodexho_ACOR = sum(ifelse(Online_EFT != 0 & Online_EFT== Sodexho_ACOR & CASH=0 & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & PayTm=0 & Others=0 ,1,0)),
TWO_Online_EFT_Others = sum(ifelse(Online_EFT != 0 & Online_EFT== Others & CASH=0 & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & PayTm=0 & Sodexho_ACOR=0 ,1,0)),
TWO_Online_EFT_Mobikwik = sum(ifelse(Online_EFT != 0 & Online_EFT== Mobikwik & CASH=0 & CARD=0 & Jio_Wallet=0 & PayTm=0 & Sodexho_ACOR=0 & Others=0 ,1,0)),

TWO_Sodexho_ACOR_Others = sum(ifelse(Sodexho_ACOR != 0 & Sodexho_ACOR== Others & CASH=0 & CARD=0 & Jio_Wallet=0 & Mobikwik=0 & Online_EFT=0 & PayTm=0 ,1,0)),
TWO_Sodexho_ACOR_Mobikwik = sum(ifelse(Sodexho_ACOR != 0 & Sodexho_ACOR== Mobikwik & CASH=0 & CARD=0 & Jio_Wallet=0 & Online_EFT=0 & PayTm=0 & Others=0 ,1,0)),

TWO_Mobikwik_Others = sum(ifelse(Mobikwik != 0 & Mobikwik== Others & CASH=0 & CARD=0 & Jio_Wallet=0 & Online_EFT=0 & PayTm=0 & Sodexho_ACOR=0 ,1,0))
)])





x <-t(MOP_data_TenderDescwise_Tag_Agg[,.(
  TWO_CASH_CARD = sum(ifelse(CASH != 0  & CASH==CARD &  Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CASH_Online_EFT = sum(ifelse(CASH != 0 & CASH==Online_EFT & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0  ,1,0)),
TWO_CASH_Jio_Wallet = sum(ifelse(CASH != 0 & CASH== Jio_Wallet &  CARD==0  & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CASH_Mobikwik = sum(ifelse(CASH != 0 & CASH== Mobikwik &  CARD==0 & Jio_Wallet==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CASH_PayTm = sum(ifelse(CASH != 0 & CASH== PayTm & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0  & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CASH_Sodexho_ACOR = sum(ifelse(CASH != 0 & CASH== Sodexho_ACOR & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0  & Others==0 ,1,0)),
TWO_CASH_Others = sum(ifelse(CASH != 0 & CASH== Others & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 ,1,0)),

TWO_CARD_Jio_Wallet = sum(ifelse(CARD != 0 & CARD== Jio_Wallet & CASH==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CARD_Mobikwik = sum(ifelse(CARD != 0 & CARD== Mobikwik & CASH==0  & Jio_Wallet==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CARD_Online_EFT = sum(ifelse(CARD != 0 & CARD== Online_EFT & CASH==0  & Jio_Wallet==0 & Mobikwik==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CARD_PayTm = sum(ifelse(CARD != 0 & CARD== PayTm & CASH==0  & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_CARD_Sodexho_ACOR = sum(ifelse(CARD != 0 & CARD== Sodexho_ACOR & CASH==0  & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Others==0 ,1,0)),
TWO_CARD_Others = sum(ifelse(CARD != 0 & CARD== Others & CASH==0  & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 ,1,0)),

TWO_PayTm_Jio_Wallet = sum(ifelse(PayTm != 0 & PayTm== Jio_Wallet & CASH==0 & CARD==0 & Mobikwik==0 & Online_EFT==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_PayTm_Mobikwik = sum(ifelse(PayTm != 0 & PayTm== Mobikwik & CASH==0 & CARD==0 & Jio_Wallet==0 & Online_EFT==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_PayTm_Online_EFT = sum(ifelse(PayTm != 0 & PayTm== Online_EFT & CASH==0 & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_PayTm_Sodexho_ACOR = sum(ifelse(PayTm != 0 & PayTm== Sodexho_ACOR & CASH==0 & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & Others==0 ,1,0)),
TWO_PayTm_Others = sum(ifelse(PayTm != 0 & PayTm== Others & CASH==0 & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & Sodexho_ACOR==0 ,1,0)),

TWO_Jio_Wallet_Others = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Others & CASH==0 & CARD==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 ,1,0)),
TWO_Jio_Wallet_Mobikwik = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Mobikwik & CASH==0 & CARD==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_Jio_Wallet_Online_EFT = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Online_EFT & CASH==0 & CARD==0 & Mobikwik==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),
TWO_Jio_Wallet_Sodexho_ACOR = sum(ifelse(Jio_Wallet != 0 & Jio_Wallet== Sodexho_ACOR & CASH==0 & CARD==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 & Others==0 ,1,0)),

TWO_Online_EFT_Sodexho_ACOR = sum(ifelse(Online_EFT != 0 & Online_EFT== Sodexho_ACOR & CASH==0 & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & PayTm==0 & Others==0 ,1,0)),
TWO_Online_EFT_Others = sum(ifelse(Online_EFT != 0 & Online_EFT== Others & CASH==0 & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & PayTm==0 & Sodexho_ACOR==0 ,1,0)),
TWO_Online_EFT_Mobikwik = sum(ifelse(Online_EFT != 0 & Online_EFT== Mobikwik & CASH==0 & CARD==0 & Jio_Wallet==0 & PayTm==0 & Sodexho_ACOR==0 & Others==0 ,1,0)),

TWO_Sodexho_ACOR_Others = sum(ifelse(Sodexho_ACOR != 0 & Sodexho_ACOR== Others & CASH==0 & CARD==0 & Jio_Wallet==0 & Mobikwik==0 & Online_EFT==0 & PayTm==0 ,1,0)),
TWO_Sodexho_ACOR_Mobikwik = sum(ifelse(Sodexho_ACOR != 0 & Sodexho_ACOR== Mobikwik & CASH==0 & CARD==0 & Jio_Wallet==0 & Online_EFT==0 & PayTm==0 & Others==0 ,1,0)),

TWO_Mobikwik_Others = sum(ifelse(Mobikwik != 0 & Mobikwik== Others & CASH==0 & CARD==0 & Jio_Wallet==0 & Online_EFT==0 & PayTm==0 & Sodexho_ACOR==0 ,1,0))
)])



MOP_data_TenderDescwise_Tag_Agg[,.(TWO_CASHCARD =sum(ifelse(CASH != 0  & CARD==CASH ,1,0)),
                                   )]


####THREE EQUAL MOP USERS
MOP_data_TenderDescwise_Tag_Agg[,TWO_CASHCARD := ifelse(CASH != 0  
                                                        & CARD==CASH 
                                                        & CASH==Online_EFT &
                                                          Online_EFT== CASH
                                                        ,"EQUAL","NOT")]



dim(MOP_data_TenderDescwise_Tag_Agg[MOP_data_TenderDescwise_Tag_Agg$CASHCARDONLINE=="EQUAL"])
##----------------------------
MOP_Sales_Distribution$Proportion <- round(MOP_Sales_Distribution$Revenue/sum(MOP_Sales_Distribution$Revenue),0)



x=MOP_data[,.(count_mobile=length(unique(MOBILE)),Tkt=length(unique(paste(STORE_NO,POS_NO,TICKET_NO,START_TIME,TRANS_DATE,sep = "|")))),
           by=CUSTOMER_NO] 

x1=MOP_data[,.(count_cust=length(unique(CUSTOMER_NO)),Tkt=length(unique(paste(STORE_NO,POS_NO,TICKET_NO,START_TIME,TRANS_DATE,sep = "|")))),
            by=MOBILE] 

### 2798043 cust with just one mobile num , >2 = 3623







All_Cust_MOP[TENDER_DESC_MAX1 %in% intersect(TENDER_DESC_MAX1, TENDER_DESC_MAX2) & 
               !is.na(TENDER_DESC_MAX1) | 
               !is.na(TENDER_DESC_MAX2)][!is.na(TENDER_DESC_MAX1), 
                                                                    .(COM_TEN_MAX = unique(TENDER_DESC_MAX1)), 
                                         by = MOBILE]

All_Cust_MOP[TENDER_DESC_MAX1 %in% intersect(TENDER_DESC_MAX1, TENDER_DESC_MAX2) & 
               !is.na(TENDER_DESC_MAX1) | 
               !is.na(TENDER_DESC_MAX2)][!is.na(TENDER_DESC_MAX1), 
                                         .(COM_TEN_MAX = length(unique(TENDER_DESC_MAX1))), 
                                         by = MOBILE]

All_Cust_MOP[, .(CNT_MAX1 = ifelse(!is.na(TENDER_DESC_MAX1), TENDER_DESC_MAX1, 0),
                 CNT_MAX2 = ifelse(!is.na(TENDER_DESC_MAX2), TENDER_DESC_MAX2, 0)), 
             by = .(MOBILE)][,.(CNT_MAX1 = length(unique(CNT_MAX1)) - 1,
                                CNT_MAX2 = length(unique(CNT_MAX2)) - 1),
                             by = .(MOBILE)]

merge(All_Cust_MOP[, .(CNT_MAX1 = ifelse(!is.na(TENDER_DESC_MAX1), TENDER_DESC_MAX1, 0),
                       CNT_MAX2 = ifelse(!is.na(TENDER_DESC_MAX2), TENDER_DESC_MAX2, 0)), 
                   by = .(MOBILE)][,.(CNT_MAX1 = length(unique(CNT_MAX1)) - 1,
                                      CNT_MAX2 = length(unique(CNT_MAX2)) - 1),
                                   by = .(MOBILE)], All_Cust_MOP[TENDER_DESC_MAX1 %in% intersect(TENDER_DESC_MAX1, TENDER_DESC_MAX2) & 
                                                                   !is.na(TENDER_DESC_MAX1) | 
                                                                   !is.na(TENDER_DESC_MAX2)][!is.na(TENDER_DESC_MAX1), 
                                                                                             .(COM_TEN_MAX = length(unique(TENDER_DESC_MAX1))), 
                                                                                             by = MOBILE], by = 'MOBILE')


All_Cust_MOP[!is.na(TENDER_DESC_MAX2) , .(CNT_MAX2 = length(unique(TENDER_DESC_MAX2))), by = .(MOBILE)]








