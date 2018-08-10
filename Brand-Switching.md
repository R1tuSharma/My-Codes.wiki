



###########################  Brand Switch RFM Code ############################



select distinct(material_no) from devdba.S_PRODUCT_MASTER
where level4 = '200204';---- Articles on which the analysis has to be done
select distinct Format_desc, format_cd from devdba.S_site_master
WHERE FORMAT_CD IN(1,3,6,14,16,27,28); 

----PREPARING THE BASE TABLE OF THE CUSTOMERS FOR THE TOTAL ANALYSIS PERIOD 01-09-16 TO 31-07-17----
  
  --ON THE CONDITION THAT THE CUSTOMERS HAVE SHOPPED IN THE FIRST TWO MONTHS AND LAST TWO MONTHS OF THE TOTAL ANALYSIS PERIOD--
  --CREATE TABLE ISA_VAL_TP_INITIAL NOLOGGING AS
INSERT INTO ISA_VAL_TP_INITIAL
(SELECT TS.TRANS_DATE,TS.STORE_NO,TS.POS_NO,TS.TICKET_NO,TS.TICKET_START_TIME,
(TS.TRANS_DATE||TS.STORE_NO||TS.POS_NO||TS.TICKET_NO||TS.TICKET_START_TIME) TKT,
TS.CUSTOMER_NO,TS.GROSS_AMT,TS.SALE_QTY,TS.DISCOUNT_AMT,TS.DISCOUNT_QTY,TS.INTERNAL_NO,
SM.FORMAT_CD,SM.FORMAT_DESC,SM.CITY,SM.REGION
FROM DEVDBA.A_ITT_ITEM_SALES TS
JOIN DEVDBA.S_SITE_MASTER SM
ON TS.STORE_NO = SM.STORE_NO
WHERE SM.FORMAT_CD IN(1,3,6,14,16,27,28)  AND 
TS.SALE_QTY > 0 AND TS.GROSS_AMT > 0 AND TS.GROSS_AMT > ABS(TS.DISCOUNT_AMT)
AND TS.TRANS_DATE BETWEEN '01-JUN-17' AND '31-JUL-17'  -- 508572 rows created
--AND TS.TRANS_DATE BETWEEN '01-MAY-17' AND '31-MAY-17'  -- 240423 rows created
--AND TS.TRANS_DATE BETWEEN '01-MAR-17' AND '30-APR-17'  -- 506153 rows created
--AND TS.TRANS_DATE BETWEEN '01-JAN-17' AND '28-FEB-17'  -- 495300 rows created
--AND TS.TRANS_DATE BETWEEN '01-NOV-16' AND '31-DEC-16'  -- 488370 rows created
--AND TS.TRANS_DATE BETWEEN '01-SEP-16' AND '31-OCT-16'  -- 466435 rows created
AND TS.CUSTOMER_NO IS NOT NULL);


-- Create below table only after inserting data for complete analysis period ---
  -- This table is merging of Product Master table with above created table ---
  Create table ISA_VAL_TP_BASE nologging as
SELECT TS.*,PM.BRAND_ID,PM.BRAND_ID_DESC,PM.LEVEL4,PM.LEVEL4_DESC,PM.LEVEL5,
PM.LEVEL5_DESC,PM.MEDIUM_DESC,PM.MATERIAL_NO,PM.NET_WEIGHT_GMS 
from ISA_VAL_TP_INITIAL TS,
DEVDBA.S_PRODUCT_MASTER PM
where TS.INTERNAL_NO = PM.MATERIAL_NO and 
PM.LEVEL5 IN ('200204002', '200704001', '200704002', '200705001') AND
PM.PH_level10 IN ('250304001', '250304002', '250304005', '250304006', '250304007');

SELECT distinct level5, level5_desc FROM ISA_VAL_tp_BASE;

SELECT COUNT (CUSTOMER_NO),COUNT(TKT),
COUNT (DISTINCT TKT),COUNT (DISTINCT CUSTOMER_NO)
FROM ISA_VAL_TP_BASE;
--2652303	  2652303	  2458672	  1354625

select count( distinct customer_no) from Isa_Val_Tp_Base;
--1354625

--====== Preparing a total base for the analysis conditioning that the customers have shopped 
--	in first two months and last two months of the total analysis period ======
  
  --Total Analysis Period : Sep 2016 - Jul 2017

create table isa_bs_base_new nologging as
select c.*,(c.BRAND_ID||c.LEVEL5)Descp_ID,(c.BRAND_ID_DESC||c.LEVEL5_DESC)Descp
from 
(select distinct customer_no from ISA_VAL_TP_BASE
where TRANS_DATE between '01-sep-16' AND '31-oct-16'
--and LEVEL4 = '200204'  ---200204	ORAL HYGN
and BRAND_ID is not null)a,
(select distinct customer_no from ISA_VAL_TP_BASE
 where TRANS_DATE between '01-jun-17' AND '31-jul-17'
 --and LEVEL4 = '200204'  ---200204	ORAL HYGN
 and BRAND_ID is not null)b,
ISA_VAL_TP_BASE c
where a.customer_no=b.customer_no
and a.customer_no=c.customer_no
--and LEVEL4 = '200204'  ---200204	ORAL HYGN
and BRAND_ID is not null;

drop table isa_bs_base_new ;
--select distinct level5_desc from devdba.s_product_master
--where ph_LEVEL10 in ('250304001', '250304002', '250304005', '250304006', '250304007');

select count(distinct customer_no) from isa_bs_base_new; ---75335
select * from isa_bs_base_new;


--============================Removing Outliers(two queries)=====================
  
  --===== Removing those customers as outliers who have made more than two tickets in a single day
--              (keeping customers with at the most two tickets) ===========
  
  create table isa_bs_base_new1 nologging as
select b.* from(
  select customer_no, max(cnt)Max_cnt from( 
    select CUSTOMER_NO, trans_date, count(distinct TKT)cnt from ISA_BS_BASE_NEW
    GROUP BY CUSTOMER_NO, trans_date) GROUP BY customer_no)a,
ISA_BS_BASE_NEW b
where a.customer_no=b.customer_no 
and a.max_cnt <= 2;

select count(distinct customer_no) from isa_bs_base_new1; ---75164
select * from isa_bs_base_new1;


--===== Removing those customers as outliers who have purchased more than three distinct brands in a single day
--              (keeping customers with at the most three distinct brands) =========== 
  
  create table isa_bs_base_new2 nologging as
select b.* from 
(select distinct customer_no, max(cnt) max_cnt from(
  select customer_no, trans_date, count(distinct BRAND_ID_DESC) cnt from isa_bs_base_new1
  where BRAND_ID is not null
  group by customer_no, trans_date) GROUP BY customer_no) a,
isa_bs_base_new1 b
where a.customer_no = b.customer_no
and b.BRAND_ID is not null
and a.max_cnt <= 3;

select count(distinct customer_no) from isa_bs_base_new2; ---75076
select * from isa_bs_base_new2;

select min(a.tkt_cnt),max(a.tkt_cnt) from 
(select distinct customer_no dc, count(distinct TKT)tkt_cnt
from isa_bs_base_new2 group by customer_no)a,
isa_bs_base_new2 b
where a.dc = b.customer_no; --2	  102

select count (distinct a.dc),a.tkt_cnt from 
(select distinct customer_no dc, count(distinct TKT) tkt_cnt
from isa_bs_base_new2 group by customer_no) a,
isa_bs_base_new2 b
where a.dc = b.customer_no
group by a.tkt_cnt
order by a.tkt_cnt;

SELECT SUM(BYTES/1024/1024/1024) SIZE_GB FROM USER_SEGMENTS
WHERE SEGMENT_NAME = 'ISA_FRS_TP_SUB8';

--============= Base tables according to rolling period=============
  drop table isa_bs_base_new3;

create table isa_bs_base_new3 nologging as 
(select b.CUSTOMER_NO,b.TKT,b.TRANS_DATE,b.MATERIAL_NO,b.MEDIUM_DESC,b.BRAND_ID,
b.BRAND_ID_DESC,b.LEVEL4,b.LEVEL4_DESC,b.LEVEL5,b.LEVEL5_DESC
from 
(select distinct customer_no, count(distinct TKT) tkt_cnt
from isa_bs_base_new2 group by customer_no) a,
isa_bs_base_new2 b
where a.customer_no = b.customer_no
and a.tkt_cnt between 6 and 16);
------ A customer should have atleast 6 distinct tickets and at most 16 in the analysis period

select count(distinct customer_no) from isa_bs_base_new3; --25593
select * from isa_bs_base_new3;

drop table isa_bs_base_new7;

create table isa_bs_base_new7 nologging as 
select distinct CUSTOMER_NO, trans_date,(Customer_no||trans_date)Cust_date,BRAND_ID,BRAND_ID_DESC 
from isa_bs_base_new3
where trans_date between '01-SEP-16' and '31-JUL-17'; 
---6 months rolling period

select count(distinct customer_no) from isa_bs_base_new7; 
---25593 25560 25556 25558 25550 25593   -- overall 25593
select * from isa_bs_base_new7;

drop table isa_FRS_TP_sub7;
create table isa_FRS_TP_sub7 nologging as 
Select a.CUSTOMER_NO,
a.Cust_date,
a.brand_id_desc,
rank() OVER (PARTITION BY  a.Cust_date ORDER BY a.brand_id_desc DESC) as Rank ---- ranking the distinct brands purchased in a day
from isa_bs_base_new7 a;

select count(distinct customer_no) from isa_FRS_TP_sub7; --25593 25560 25556 25558 25550 25593    -- overall 25593
select * from isa_FRS_TP_sub7; 
select count(*) from isa_FRS_TP_sub7; ---115060 113195 109988 110052 112726 114604   -- overall 212529

drop table isa_FRS_TP_sub8;
Create table isa_FRS_TP_sub8 nologging as 
select distinct c.* 
  from
(select B.CUSTOMER_NO,
B.Cust_date,
(case when(B.brand_count = 1) then A.brand_id_desc else 'Z' end) as brand  ---  When more than one brand is purchased in a single day it is tagged as Z
from isa_FRS_TP_sub7 A,
--2. ends here
--3. for a particular customer-ticket combination calculate the count of ranks
(select a.CUSTOMER_NO,
a.Cust_date,
count(a.rank)brand_count  
from 
--4. Replication of SELECT query no 2
isa_FRS_TP_sub7 a 
--4. ends here
group by a.CUSTOMER_NO, a.Cust_date)B
--3. ends here
where b.Cust_date=a.Cust_date)c;

select count(distinct customer_no) from isa_FRS_TP_sub8; --25593 25560 25556 25558 25550 25593   -- overall 25593
select count(*) from isa_FRS_TP_sub8; ---106344 104666 101622 101619 104044 105748  -- overall 196265
select * from isa_FRS_TP_sub8;

drop table isa_FRS_TP_sub9;
Create table isa_FRS_TP_sub9 nologging as
select a.*,
lead(a.brand) over(partition by a.CUSTOMER_NO order by to_date(substr(CUST_DATE,17,25))) as diff  -- to get the switches in brand 
from isa_FRS_TP_sub8 a;

select count(distinct customer_no) from isa_FRS_TP_sub9;  ---25593 25560 25556 25558 25550 25593   -- overall 25593
select count(*) from isa_FRS_TP_sub9; --106344 104666 101622 101619 104044 105748   -- overall 196265
select * from isa_FRS_TP_sub9;

drop table isa_FRS_TP_BS_1;
Create table isa_FRS_TP_BS_1 nologging as
select a.CUSTOMER_NO as PCUST_NO,
a.brand as from_brand,
a.diff as to_brand,
count(a.CUSTOMER_NO) as shift_count --- counting the switches
from isa_FRS_TP_sub9 a
where a.diff is not null 
group by a.CUSTOMER_NO, a.brand, a.diff 
order by 1,2,3 asc; 

select count(distinct pcust_no)from isa_FRS_TP_BS_1; --	25401 25181 25138 25178 25152 25394  -- overall 25593
select * from isa_FRS_TP_BS_1;


--============= Diffused Loyal ===============
  drop table isa_bs_diffused_1;
--select * from isa_bs_diffused_1 
--where rownum <= 10;
create table isa_bs_diffused_1 nologging as
(select b.* from
(select customer_no, total_tkt, Z_tkt, round(Z_tkt/total_tkt,2) Z_prcnt from 
(select customer_no, count(*) total_tkt, count(case when brand = 'Z' then 'Brand' end)Z_tkt from isa_FRS_TP_sub8
group by customer_no)) a,
isa_FRS_TP_BS_1 b
where a.customer_no = b.pcust_no
and Z_prcnt >= 0.75);  -- More than 75% times customers buying more than one brand in a single day then diffused loyal 

select * from isa_bs_diffused_1;
select count(distinct pcust_no) from isa_bs_diffused_1; -- 125
--317 319 323 317 324 340  -- overall 125


--======  Taking Brand_wise Count of Diffused Customers ==================
  select Brand_id_desc, count(distinct pcust_no)
from 
(select distinct pcust_no, CUST_DATE,BRAND_ID_DESC,RANK
from isa_bs_diffused_1 a,
isa_FRS_TP_sub7 b
where a.pcust_no=b.customer_no)
group by Brand_id_desc; 


--==================  Totally Brand_Loyal ================
  drop table isa_bs_brand_1;
Create table isa_bs_brand_1 nologging as
(select b.* from
(select pcust_no, count(*)total_shift from isa_FRS_TP_BS_1
group by pcust_no)a,
isa_FRS_TP_BS_1 b
where a.pcust_no= b.pcust_no
and total_shift = 1  -----Bought the same brand through so the shift count will be one 
and From_Brand = To_Brand
and From_brand <> 'Z'); ---- Excluding Z

select count(distinct pcust_no) from isa_bs_brand_1;--11559 11794 12217 12291 12118 11908   -- overall 8178
select * from isa_bs_brand_1;

--=======================Brand Wise Count of Totally Brand Loyal Customers =============================
  
  select from_brand, count(distinct pcust_no) from isa_bs_brand_1 group by from_brand;

--===================================== Drift Loyal ========================
  --Drifter are those who have bought only two brands in the total analysis period.

drop table isa_bs_drift_1;
create table isa_bs_drift_1 nologging as
select customer_no,brand1,cnt1,brand2,cnt2
from(
  select customer_no,(brand)brand1, (cnt)cnt1,
  lead(brand) over(partition by CUSTOMER_NO order by Brand)brand2,
  lead(cnt) over(partition by CUSTOMER_NO order by Brand)cnt2 --- Changed the ordering column to brand from cnt as some of the customers were removed because of the random ordering
  from
  (select b.customer_no, b.brand, count(*)cnt --- customer wise brand wise count 
  from
  (select b.customer_no, count(distinct b.brand)brnd_cnt from
  ((select distinct customer_no from isa_FRS_TP_sub8)
  minus
  (select distinct customer_no from isa_FRS_TP_sub8 where brand = 'Z'))a, -- subtracting the Z's
  isa_FRS_TP_sub8 b
  where a.customer_no=b.customer_no 
  group by b.customer_no)a,
  isa_FRS_TP_sub8 b
  where a.customer_no = b.customer_no
  and brnd_cnt = 2  ----- should have brought only two brands
  group by b.customer_no, b.brand))
  where brand2 is not null
  and cnt2 is not null
  and cnt1=cnt2  --- bought equal number of times
  ;
  select * from isa_bs_drift_1;
  select count(distinct customer_no) from isa_bs_drift_1; ---880 889 922 882 845 826  -- overall 235
  
  
  --======================= Brand wise count of Drift Customers ===========
  select Brand, count(distinct customer_no) from 
  (select a.customer_no, BRAND from isa_bs_drift_1 a,
  isa_FRS_TP_sub8 b
  where a.customer_no = b.customer_no)
  group by Brand;
  
  
  --====================== Last Purchase Loyal===========================
  drop table isa_bs_lst_prchse_1;
  create table isa_bs_lst_prchse_1 nologging as
  select c.pcust_no,c.from_brand brand ,c.total_cnt,c.brnd_cnt,c.prct,d.max_trans_date from (
  (select pCust_no,From_brand ,total_cnt,brnd_cnt,max(prct) prct from  (
  select x.pCust_no,y.From_brand,x.total_cnt,y.brnd_cnt,round((y.brnd_cnt/x.total_cnt),2) prct  from 
  (select b.pcust_no,sum(shift_count)total_cnt --- total shift count
  from 
  ((select distinct pcust_no from isa_FRS_TP_BS_1)
  minus
  (select distinct pcust_no from isa_bs_brand_1)--- minus brand loyals
  minus
  (select distinct pcust_no from isa_bs_diffused_1)--minus diffused 
  minus
  (select distinct customer_no from isa_bs_drift_1)-- minus drifters
  minus
  (select Distinct Customer_no from isa_FRS_TP_sub9 where brand = 'Z'))a,-- minus 'Z' tagged customers
  isa_FRS_TP_BS_1 b
  where a.pcust_no= b.pcust_no
  group by b.pcust_no) x,
  (select pcust_no,From_brand, sum(shift_count)brnd_cnt --- shift count of brand when to_brand= from_brand
  from
  isa_FRS_TP_BS_1
  where From_Brand = To_Brand  --=== last purchase is same
  and FROM_BRAND <> 'Z' --== excluding the Z
  group by pcust_no, From_brand) y
  where x.pcust_no = y.pcust_no)
  group by pCust_no, From_brand, total_cnt, brnd_cnt
  having max(prct) >= 0.75)) c,
  (select a.customer_no,a.brand,a.trans_date,b.max_trans_date from 
  (select Customer_no,brand,max(to_date(substr(CUST_DATE,17,25)))trans_date --last trans_date for each brand for each customer
  from isa_FRS_TP_sub9
  group by Customer_no,brand ) a,
  (select Customer_no,max(to_date(substr(CUST_DATE,17,25))) max_trans_date --last trans_date of each customer
  from isa_FRS_TP_sub9
  group by Customer_no) b
  where a.customer_no = b.customer_no
  and a.trans_date = b.max_trans_date) d 
  where c.pcust_no = d.customer_no
  and c.from_brand = d.brand;
  
  select count(distinct pcust_no) from isa_bs_lst_prchse_1; ---924 840 720 738 848 891   -- overall 3272
  select * from isa_bs_lst_prchse_1; 
  select * from isa_FRS_TP_sub9; 
  
  --========== Brand wise count of Last Purchase customers ===================
  select brand, count(distinct pcust_no) from isa_bs_lst_prchse_1 group by brand;
  
  
  --================================ Split Loyal==========================
  --==============Subtracting all other segments remaing will be the split loyals
  
  drop table isa_bs_split_1;
  create table isa_bs_split_1 nologging as
  select b.*
  from ((select distinct pcust_no from isa_FRS_TP_BS_1)
  minus
  (select distinct pcust_no from isa_bs_brand_1)
  minus
  (select distinct pcust_no from isa_bs_diffused_1)
  minus
  (select distinct customer_no from isa_bs_drift_1)
  minus 
  (select distinct pcust_no from isa_bs_lst_prchse_1)) a,
  isa_FRS_TP_sub8 b
  where a.pcust_no = b.customer_no;
  
  select count(distinct CUSTOMER_NO) from isa_bs_split_1; --11721 11339 10956 10950 11017 11429   -- overall 13828
  
  --======= Brand Wise count of Split Loyal Customers====================
  select brand, count(distinct customer_no) from isa_bs_split_1
  where brand <> 'Z'
  group by brand ;
  
  --================ Brand Wise Count of Semi-brandloyal customers ========
  --Within Split loyals if purchased one brand more than 75% times then semi brand loyal.
  
  --select count(distinct customer_no) from
  select brand, count(distinct customer_no) from 
  (select customer_no, brand, max(prcnt) from (
  select a.customer_no,brand,brand_cnt,total_cnt, round(brand_cnt/total_cnt,2)prcnt from  
  (select customer_no, count(*)total_cnt
  from isa_bs_split_1 group by customer_no)a,
  (select customer_no,brand,count(*) brand_cnt
  from isa_bs_split_1
  where brand <> 'Z' -- excluding Z
  group by customer_no, brand) b
  where a.customer_no = b.customer_no)
  having max(prcnt) >= 0.75
  group by customer_no, brand)
  group by brand; 
  
  -----3048 2929 2730 2699 2814 2957   overall 3089
  
  ------ Brands share on transactions
  
  CREATE TABLE ISA_TOOTHPASTE_DISTINCT NOLOGGING AS
  SELECT C.BRAND_ID_DESC, COUNT(distinct C.TKT) TOTAL FROM
  ((SELECT CUSTOMER_NO, BRAND_ID_DESC, TKT
  FROM ISA_VAL_TP_BASE) A,
  (SELECT CUSTOMER_NO, BRAND_ID_DESC FROM ISA_BS_BASE_NEW3 ) B
  where A.CUSTOMER_NO = B.CUSTOMER_NO
  and A.BRAND_ID_DESC = B.BRAND_ID_DESC) C
  GROUP BY C.BRAND_ID_DESC;
  
  SELECT * FROM ISA_TOOTHPASTE_DISTINCT;
  
  CREATE TABLE ISA_TOOTHPASTE_DISTINCT NOLOGGING AS
  SELECT C.BRAND_ID_DESC, COUNT(distinct C.TKT) TOTAL FROM
  (SELECT B.CUSTOMER_NO,B.BRAND_ID_DESC,A.TKT FROM 
  (SELECT CUSTOMER_NO, BRAND_ID_DESC, TKT
  FROM ISA_VAL_TP_BASE) A,
  (SELECT CUSTOMER_NO, BRAND_ID_DESC FROM ISA_BS_BASE_NEW3 ) B
  where A.CUSTOMER_NO = B.CUSTOMER_NO
  and A.BRAND_ID_DESC = B.BRAND_ID_DESC) C
  GROUP BY C.BRAND_ID_DESC;
  
  
  ------ Last Purchase Loyal customers of patanjali
  
  select iv.brand_id_desc,iv.format_desc,iv.region,iv.city,count(distinct v.customer_no)
  from (select * from
  (select B.customer_no, trans_date, (BRAND)from_brand, (DIFF)to_brand
  from
  (select b.CUSTOMER_NO, max(to_date(substr(CUST_DATE,17,25)))trans_date
  from isa_bs_lst_prchse_1 a,
  isa_FRS_TP_sub9 b 
  where a.pcust_no= b.customer_no
  and b.brand=b.diff
  and b.Brand <> 'Z' --- excluding Z
  group by b.CUSTOMER_NO)A,
  isa_FRS_TP_sub9 B
  where a.customer_no = b.customer_no
  and a.trans_date= (to_date(substr(b.CUST_DATE,17,25))))
  where to_brand = 'PATANJALI') v
  join isa_val_tp_base iv
  on v.customer_no = iv.customer_no
  group by iv.brand_id_desc,iv.format_desc,iv.region,iv.city;
  
  ------ Diffused Loyals buying patanjali
  
  select iv.region,iv.city,iv.format_desc,iv.brand_id_desc,iv.net_weight_gms,count(distinct customer_no),sum(sale_qty)from
  (select distinct iv.region,iv.city,iv.format_desc,iv.brand_id_desc,iv.tkt,
  iv.net_weight_gms,iv.customer_no,(iv.sale_qty)
  from ((select distinct pcust_no, CUST_DATE,BRAND_ID_DESC,RANK
  from isa_bs_diffused_1 a,
  isa_FRS_TP_sub7 b
  where a.pcust_no = b.customer_no
  and a.to_brand = 'PATANJALI') v
  join isa_val_tp_base iv
  on v.pcust_no = iv.customer_no))iv
  group by iv.brand_id_desc,iv.format_desc,iv.region,iv.city,iv.net_weight_gms
  order by iv.region,iv.city,iv.format_desc,iv.brand_id_desc,iv.net_weight_gms;
  
  ---- Drifters buying PATANJALI----
  
  select iv.region,iv.city,iv.format_desc,iv.brand_id_desc,iv.net_weight_gms,count(distinct customer_no),sum(sale_qty)from
  (select distinct iv.region,iv.city,iv.format_desc,iv.brand_id_desc,iv.tkt,
  iv.net_weight_gms,v.customer_no,(iv.sale_qty)
  from((select distinct a.customer_no, BRAND from isa_bs_drift_1 a,
  isa_FRS_TP_sub8 b
  where a.customer_no = b.customer_no
  and a.brand2 = 'PATANJALI') v
  join isa_val_tp_base iv
  on v.customer_no = iv.customer_no))iv
  group by iv.brand_id_desc,iv.format_desc,iv.region,iv.city,iv.net_weight_gms
  order by iv.region,iv.city,iv.format_desc,iv.brand_id_desc,iv.net_weight_gms;
  
  --select * from isa_bs_base_new;
  
  --================== Data for customers purchased Patanjali in Aug ===========
  
  --CREATE TABLE ISA_VAL_TP_AUG NOLOGGING AS
  Insert into ISA_VAL_TP_AUG
  (SELECT TS.CUSTOMER_NO, TS.INTERNAL_NO
  FROM DEVDBA.A_ITT_ITEM_SALES TS,
  DEVDBA.S_SITE_MASTER SM
  where TS.STORE_NO = SM.STORE_NO
  and SM.FORMAT_CD IN(1,3,6,14,16,27,28) AND 
  TS.SALE_QTY > 0 AND TS.GROSS_AMT > 0 AND TS.GROSS_AMT > ABS(TS.DISCOUNT_AMT) AND
  --TS.TRANS_DATE BETWEEN '01-AUG-16' AND '15-AUG-16'  --17847501 rows created
  TS.TRANS_DATE BETWEEN '16-AUG-16' AND '31-AUG-16'  --14782970 rows created
  AND TS.CUSTOMER_NO IS NOT NULL);
  
  select count(*) from ISA_VAL_TP_AUG;
  
  Create table Isa_val_tp_aug_Final nologging as 
  (Select A.Customer_no, PM.Brand_id_desc
  from Isa_val_tp_aug A,
  DEVDBA.S_PRODUCT_MASTER PM
  where A.INTERNAL_NO = PM.MATERIAL_NO
  and PM.LEVEL5 IN ('200204002', '200704001', '200704002', '200705001') AND
  PM.PH_level10 IN ('250304001', '250304002', '250304005', '250304006', '250304007')
  AND PM.BRAND_ID = 'E455');
  
  select count(*) from ISA_VAL_TP_AUG_FINAL;  --66419
  select distinct ph_level10 from devdba.S_PRODUCT_MASTER
  where LEVEL5 IN ('200204002', '200704001', '200704002', '200705001');
  
  --select count(distinct customer_no) from  ---8178
  --select brand_id_desc, format_desc, round(sum(cnt)/count(cnt),2) from
  (select customer_no, formaT_cd, format_desc, region, city, brand_id, brand_id_desc,
  count(distinct tkt) cnt from
  (select a.TKT, a.customer_no, a.format_cd, a.format_desc, a.region, a.city,
  a.brand_id, a.brand_id_desc from ISA_VAL_TP_BASE a,
  isa_bs_brand_1 b
  where a.customer_no = b.pcust_no
  and brand_id is not null)
  group by customer_no, formaT_cd, format_desc, region, city, brand_id, brand_id_desc)
  --group by brand_id_desc, format_desc
  ;
  
  --E333	COLGATE
  --E455	PATANJALI
  