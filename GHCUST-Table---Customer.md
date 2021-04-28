`select CSCUST#, CSLNAME, CSFNAME, CSZIP,`
       `substring(CSusrfld, 12,10) AS phone, `
       `substring(CSusrfld, 30, 1) AS optin `
`from ghcust`
`where csemail = 'deleppo@comcast.net'`

`select * from ghcust where cscust# like '%8192313156'`