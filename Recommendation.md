####################################################################
#          Recommendation Value(F+S) West-Bengal New Requirement   #
#           to be done for 3Levels- Brick,Brick+Brand,Article      #
#           having following filters:                              #
#                                                                  #
#          1)	FRESH FRUITS & VEGETABLES (10)                       #
#          2)	DIARY (14)                                           #
#          3)	CONCESSIONAIRE SERVICES (75)                         #
#          4)	CONSUMABLES (99)                                     #
#          5)	Brand names which are NA & LOOSE                     #
#          6)	Article codes for LOOSE shared by Viven              #
#                                                                  #
#                                                                  #
#       Data Analysis Period: 1-Jan-2018 to 30-Jun-2018            #
#       Creation Date : 25-July-2018                               #
####################################################################







## Establishing Connection with HANA and Reading data to be used for Analysis

options(java.parameters = "-Xmx8024m")
library(DBI)
library(rJava)
library(RJDBC)
jdbcDriver <- JDBC(driverClass = "com.sap.db.jdbc.Driver", classPath = "/usr/sap/hdbclient/ngdbc.jar")
# jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_ANALYST" ,"Analyst$123")
jdbcConnection <- dbConnect(jdbcDriver,"jdbc:sap://10.131.122.11:30015;10.131.122.13:30015;10.131.122.14:30015/?autocommit=false","RR_RUSER" ,"RRa@1234")

Sys.time()
Value_WB_data_JanJun18 <- dbGetQuery(jdbcConnection,  "select * from Wpooja_RECOM_VALUE_JULY18 where REGION = 'WB';")   ### dim - 5470693  19
Sys.time()

head(Value_WB_data_JanJun18)
dim(Value_WB_data_JanJun18)

# Data Backup
save(Value_WB_data_JanJun18,file = "Value_WB_1Jan2018_30Jun2018.RData",compress = TRUE)


                       ########################### Recommendation ###############################

library(data.table)
setDT(Value_WB_data_JanJun18)


######### Applying Filters 

Value_WB_data_JanJun18 <- Value_WB_data_JanJun18[!LEVEL2 %in% c('75', '99', '10', '14')] #

Value_WB_data_JanJun18 <- Value_WB_data_JanJun18[!INTERNAL_NO %in% c(490155005,490155015,490174095,490175352,490175353,490176161,490198093,490198098,
                                                   490198099,490201490,490201508,490267177,490379607,490547821,490563302,490740510,
                                                   490794213,490155012,490175354,490200922,490201501,490155011,490200923,490201489,
                                                   490201510,490794215,490794217,490155004,490176160,490198095,490379608,490402838,
                                                   490479126,490563296,490155010,490794209,490200924,491278229,490200920,490198092,
                                                   490233325,491251569,490155006,490155008,490174097,490175350,490188092,490198096,
                                                   490201500,490357681,490372760,490372761,490391564,490393795,490427667,490442567,
                                                   490488107,490520082,490540353,490777571,490794219,490201487,490233321,490174099,
                                                   490175351,490373733,490373734,490373736,490490728,490490729,490490730,490490731,
                                                   490490732,490490734,490794214,490200921,490201482,490201483,490201512,490341430,
                                                   490341437,490423879,491129539,490201505,490341432,490413749,490442566,490488106,
                                                   490568466,491208956,490341436,490547822,491092391,491127259,491168157,490201496,
                                                   490201497,490469779,490618236,490618237,490618239,490618240,490618241,490633101,
                                                   490633103,491227634,490201498,490359778,490373737,490618234,490618235,490618238,
                                                   490441748,490675811,490201488,490201503,490201514,490201493,490201494,490233317,
                                                   490233326,490551457,490675810,490233322,490233323,490307893,490391566,490409777,
                                                   490794216,490201506,490393063,490307892,490309155,490341433,490373148,490393771,
                                                   490503742,490503743,490801534,491379166,490201502,490488108,490568491,490585960,
                                                   491186785,491187343,491299079,490503700,490503741,491136671,491180614
)] #

# CHECKING FOR NA's
apply(Value_WB_data_JanJun18,2, function(X)sum(is.na(X))) # BRAND_ID_DESC has NA's # 8091 
# ===================================================================================


# REMOVING NA's and LOOSE Brand FROM Data 
Value_WB_data_JanJun18 <- Value_WB_data_JanJun18[!is.na(BRAND_ID_DESC) & !BRAND_ID %in% c('06515', '06688')] #


# ===================================================================================
# 10 <- FRESH FRUITS & VEGATABLES(Level2)
# 14 <- DIARY(Level2)
# 75 <- CONCESSIONAIRE SERVICES(Level2)
# 99 <- CONSUMABLES(Level2)
# 06515,06688 <- LOOSE(Brand_Id)
#Removing NA's

# After applying the above filters subset the data according to your requirement for HPC, FOOD Excluding STAPLES or STAPLES.

# ===================================================================================
# COLUMN OF BRAND-BRICK, =============================================================
Value_WB_data_JanJun18[, ":="( BRAND_LVL5_DESC = paste(BRAND_ID_DESC,LEVEL5_DESC, sep = " | "),
                      BRAND_LVL5 = paste(BRAND_ID,LEVEL5, sep = " | ")
)]

head(Value_WB_data_JanJun18)
dim(Value_WB_data_JanJun18) #960973 



###########################################################################################################################


############################################### Health and Personal Care(HPC) ######################################## 

WB_HPC_data <- Value_WB_data_JanJun18[LEVEL1 == '901']
dim(WB_HPC_data) #200988

#-------------------------------------------------------------------------------------------------------------------------

############################################### Food(Excluding Staples) ######################################## 

WB_Food_data <- Value_WB_data_JanJun18[LEVEL1 == '900' & !(LEVEL2 %in% c('18'))]
dim(WB_Food_data) #397339

#-------------------------------------------------------------------------------------------------------------------------

###############################################  STAPLES  ######################################## 

WB_STAPLES_data <- Value_WB_data_JanJun18[LEVEL2 %in% c('18')]
dim(WB_STAPLES_data) #312216 

#-------------------------------------------------------------------------------------------------------------------------



#######################################################################################################################################
### --------------------------------------------- Recommendation  -------------------------------------------------##

################################## ------------------- BRICK  ----------------------------- ##################################


file_size <- function(x, in.units = 'Mb'){format(object.size(x), units = in.units)}
fun_len_uni <- function(x) {length(unique(x))}



#Data <- WB_HPC_data
#Data <- WB_Food_data
#Data <- WB_STAPLES_data

# library(data.table)
# setDT(Data)


Data <- Data[!is.na(BRAND_ID_DESC) & !BRAND_ID %in% c('06515', '06688')]



# Brick Level

MBA_Value <- unique(Data[,.(TKT, LEVEL5, LEVEL54_DESC = paste(LEVEL5_DESC, LEVEL4_DESC, sep = '|'), 
                            WEIGHT_FLAG = 1)])
uni_levels <- unique(MBA_Value[,.(LEVEL5, LEVEL54_DESC)])
MBA_Value_Part <- MBA_Value[order(TKT),list(TKT, LEVEL5, LEVEL54_DESC,WEIGHT_FLAG)]   # 1315243
TKT_code <- paste('A',1:fun_len_uni(MBA_Value_Part$TKT),sep = '_')
Primary_key_index <- unique(MBA_Value_Part$TKT)
coding_file <- data.table(PRIMARY_CD = Primary_key_index, TKT_CD = TKT_code)
LEVEL_ID_index <- unique(MBA_Value_Part$LEVEL5)
Primary_key_index <- data.table(TKT = Primary_key_index, INDEX1 = 1:length(Primary_key_index), 
                                stringsAsFactors = FALSE)

Item_ID_index <- data.table(LEVEL5 = LEVEL_ID_index, INDEX2 = 1:length(LEVEL_ID_index), 
                            stringsAsFactors = FALSE)



# Indexing 10 sec
proc <- proc.time()
# system.time(MBA_Value_Part <- plyr::join(MBA_Value_Part, Primary_key_index, by = "TKT", 
#                                          type = 'left', match = 'all'))
#  user  system elapsed 
# 7.782   0.008   7.780

system.time(MBA_Value_Part <- merge(MBA_Value_Part, Primary_key_index, by = 'TKT', all.x = TRUE))
#   user  system elapsed 
# 0.367   0.005   0.372
# MBA_Value_Part1 <- merge(MBA_Value_Part, Primary_key_index, by = "TKT", all.x = TRUE)

# system.time(MBA_Value_Part <- plyr::join(MBA_Value_Part, Item_ID_index, by = "LEVEL5", 
#                                          type = "left", match = "all"))
#  user  system elapsed 
# 3.134   0.011   3.141

system.time(MBA_Value_Part <- merge(MBA_Value_Part, Item_ID_index, by = 'LEVEL5', all.x = TRUE))
#  user  system elapsed 
# 0.160   0.001   0.161
MBA_Value_Part <- unique(MBA_Value_Part)

# save(Product_affinity_test3,file = "Dense_Matrix_Index_Gen_code.RData")
#-------------------------------------------------------------------------------------------------------------------------
library(Matrix)
proc <- proc.time()  # 2 sec
FD_Mat_sparse_opt <- sparseMatrix(i = MBA_Value_Part$INDEX1,
                                  j = MBA_Value_Part$INDEX2,
                                  x = MBA_Value_Part$WEIGHT_FLAG,
                                  dimnames = list(coding_file$TKT_CD, Item_ID_index$LEVEL5))


#--------------------------------------------------------------------------------------------------------------------

library(qlcMatrix)

system.time(
  FD_CosSim_Sparse_opt_code <- cosSparse(FD_Mat_sparse_opt)         # 30 sec
)


#---------------------------------- final recommendation----------------------------------------

# Revise value of alpha
Recom_mod <- function(x, Rec_Product = 16L, alpha = 0.01){
  k = sum(x > alpha)
  if (k == 0L) {output = rep(NA,Rec_Product)} else if (k < Rec_Product) {
    output = c(names(x)[order(x, decreasing = TRUE)[1:k]], rep(NA, (Rec_Product - k)))} else {
      output = names(x)[order(x, decreasing = TRUE)[1:Rec_Product]]}
  return(output)  
}   # Recommendation function

# adjustment to identify parent article
diag(FD_CosSim_Sparse_opt_code) <- 2L    

# applying above recom function
Results_opt_code_rec <- t(apply(FD_CosSim_Sparse_opt_code,1,Recom_mod))          

Results_opt_code_rec <- data.frame(Results_opt_code_rec)

#--------------------------------------------------------------------------------------------------
Results_opt_code_rec[Results_opt_code_rec[] == "NA_NA"] <- NA 

#--------------------------------------------------------------------------------------------------
names(Results_opt_code_rec) <- paste('PROD',1:16,'_CD',sep = "")
RR_Output <- Results_opt_code_rec
proc <- proc.time()
for (i in 1:16) {
  names(uni_levels) <- c(paste('PROD',i,'_CD',sep = ""), paste('PROD',i,'_DESC',sep = "")) # 4229045       8
  RR_Output <- plyr::join(RR_Output, uni_levels)
}

# system.time(
# for (i in 1:11) {
#   names(uni_levels) <- c(paste('PROD',i,'_CD',sep = ""), paste('PROD',i,'_DESC',sep = "")) # 4229045       8
#   RR_Output <- merge(RR_Output, uni_levels, all.x = TRUE)
# }
# )

write.csv(RR_Output, 'LEVEL5_RR_Output.csv', row.names = FALSE)

write.csv(Data[,.(CNT = fun_len_uni(TKT)), by = .(LEVEL5)], 'LEVEL5_TKT_CNT.csv', row.names = FALSE)

# -------------------------------------------------------------------------------------------------------

