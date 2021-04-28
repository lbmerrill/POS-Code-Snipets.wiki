Welcome to the POS-Code-Snipets wiki!

`= Odbc.Query("dsn=POSTEST", "select * from ghcust where csemail = 'deleppo@comcast.net'")`


Looking at permanent CDs
`SELECT * FROM GSCSSC/GHMIX2 WHERE MIXTYPE = 'C' and MIXECYMD = 20191231`

**Count the number of active permanent mix-match codes**
`SELECT count(*) from gscssC/GHMIX2 WHERE MIXTYPE = 'C' and MIXECYMD = 20191231`

**Count coupons for given end date**
`SELECT count(*) FROM GSCSSC/GHCOUPON WHERE CPEXPCYMD = 20190814`

MixMatch Table
GSCSSC/GHMIX2
MIXTYPE = ‘C’ 
MIXBCYMD GT 20190801
MIXID = 4899

GSCSSC/GHPLU
PLUUCLS = ‘4899’             

`SELECT pluplu, PLUUCLS, cast(PLUUCLS as int) FROM gscssc/ghplu`
`WHERE PLUUCLS = '4899'     `                                   

`SELECT MIXDESC, MIXMLOY, MIXBCYMD, MIXECYMD, MIXID FROM`
`gscssc/ghmix2 WHERE mixid = 4899          `             
