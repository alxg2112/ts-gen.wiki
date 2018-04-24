Please find below the docs for REST API endpoints.
## Generate Report

Generates report using provided CSV and (optionally) filename. 

Please note, that server does **NOT** perform any validations against provided CSV, so let's make gentlemen's agreement: you are sending correct data. Thank you!

* ### URL
     `/generate-report?raw-csv=[:raw-csv]&report-filename=[:report-filename]`

* ### Method
     `GET`

* ### URL Params

     **Required:**

     `raw-csv=[string]`

     **Optional:**

     `report-filename=[string]`

* ### Success Response

     **Code:** `200`

     **Content:** `[*.xlsx report file]`

* ### Error Response

     **Code:** any `4xx` or `5xx`

     **Content:** `whatever`

* ### Sample Call

```
curl http://192.168.236.219:1488/generate-report?report-filename=MyShit&raw-csv=1%2CImplement+a+LDAP+with+login+to+the+%22Roadmap%22+website+on+the+%22Gitlab%22+server+for+the+Xcode+project%2C+%2F+%2C%D0%A0%D0%B5%D0%B0%D0%BB%D1%96%D0%B7%D1%83%D0%B2%D0%B0%D1%82%D0%B8+LDAP+%D0%B7+%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D1%96%D1%94%D1%8E+%D0%B2+%D0%B2%D0%B5%D0%B1-%D1%81%D0%B0%D0%B9%D1%82+%22Roadmap%22+%D0%BD%D0%B0+%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%96+%22Gitlab%22+%D0%B4%D0%BB%D1%8F+%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83+Xcode%0D%0A2%2CImplement+a+Calc+for+the+%22Terminal%22+elements+to+the+%22PhMd%22+system+using+JavaScript%2C+%2F+%2C%D0%A0%D0%B5%D0%B0%D0%BB%D1%96%D0%B7%D1%83%D0%B2%D0%B0%D1%82%D0%B8+Calc+%D0%B4%D0%BB%D1%8F+%D0%B5%D0%BB%D0%B5%D0%BC%D0%B5%D0%BD%D1%82%D1%96%D0%B2+%E2%80%9CTerminal%E2%80%9D+%D0%B2+%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%83+%C2%ABPhMd%C2%BB+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+JavaScript%0D%0A3%2CImplement+a+JSON+that+adds+an+inheritance+to+the+%22RedStone%22+product+using+Pascal%2C+%2F+%2C%D0%A0%D0%B5%D0%B0%D0%BB%D1%96%D0%B7%D1%83%D0%B2%D0%B0%D1%82%D0%B8+JSON+%D1%8F%D0%BA%D0%B8%D0%B9+%D0%B4%D0%BE%D0%B4%D0%B0%D1%94+%D1%81%D0%BF%D0%B0%D0%B4%D0%BA%D0%BE%D0%B2%D1%96%D1%81%D1%82%D1%8C+%D1%83+%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82+%22RedStone%22+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+Pascal%0D%0A4%2CModify+the+Terminal+for+virus+scanning+to+the+%22PCHA%22+system+using+Lua%2C+%2F+%2C%D0%97%D0%BCi%D0%BD%D0%B8%D1%82%D0%B8+Terminal+%D0%B4%D0%BB%D1%8F+%D1%81%D0%BA%D0%B0%D0%BD%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F+%D0%BD%D0%B0+%D0%B2%D1%96%D1%80%D1%83%D1%81%D0%B8+%D0%B2+%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%83+%C2%ABPCHA%C2%BB+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+Lua%0D%0A5%2CDevelop+a+DNS+for+virus+scanning+in+the+%C2%ABPCHA%C2%BB+product+using+Pascal%2C+%2F+%2C%D0%A0%D0%BE%D0%B7%D1%80%D0%BE%D0%B1%D0%B8%D1%82%D0%B8+DNS+%D0%B4%D0%BB%D1%8F+%D1%81%D0%BA%D0%B0%D0%BD%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F+%D0%BD%D0%B0+%D0%B2%D1%96%D1%80%D1%83%D1%81%D0%B8+%D1%83+%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82%D1%96+%C2%ABPCHA%C2%BB+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+Pascal%0D%0A6%2CImplement+the+dynamic+LDAP+for+the+%22HiLoad%22+utility+in+the+%22PhMd%22+product+using+C%2B%2B%2C+%2F+%2C%D0%A0%D0%B5%D0%B0%D0%BB%D1%96%D0%B7%D1%83%D0%B2%D0%B0%D1%82%D0%B8+%D0%B4%D0%B8%D0%BD%D0%B0%D0%BC%D1%96%D1%87%D0%BD%D0%B8%D0%B9+LDAP+%D0%B4%D0%BB%D1%8F+%D1%83%D1%82%D0%B8%D0%BB%D1%96%D1%82%D0%B8+%C2%ABHiLoad%C2%BB+%D1%83+%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82%D1%96+%22PhMd%22+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+C%2B%2B%0D%0A7%2CImplement+the+dynamic+Bitcoin+for+the+UI+protocol+on+the+%22Calc%22+server+for+the+Xcode+project%2C+%2F+%2C%D0%A0%D0%B5%D0%B0%D0%BB%D1%96%D0%B7%D1%83%D0%B2%D0%B0%D1%82%D0%B8+%D0%B4%D0%B8%D0%BD%D0%B0%D0%BC%D1%96%D1%87%D0%BD%D0%B8%D0%B9+Bitcoin+%D0%B4%D0%BB%D1%8F+%D0%BF%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB%D1%83+UI+%D0%BD%D0%B0+%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%96+%22Calc%22+%D0%B4%D0%BB%D1%8F+%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83+Xcode%0D%0A8%2CCreate+a+Help+for+the+%22HiLoad%22+utility+in+the+%22PhMd%22+system+using+Lua%2C+%2F+%2C%D0%A1%D1%82%D0%B2%D0%BE%D1%80%D0%B8%D1%82%D0%B8+Help+%D0%B4%D0%BB%D1%8F+%D1%83%D1%82%D0%B8%D0%BB%D1%96%D1%82%D0%B8+%C2%ABHiLoad%C2%BB+%D0%B2+%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%96+%C2%ABPhMd%C2%BB+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+Lua%0D%0A9%2CInstall+the+library+that+adds+an+inheritance+to+the+%22NoAssist%22+system+using+HTML%2C+%2F+%2C%D0%92%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D0%B8+%D0%B1i%D0%B1%D0%BBi%D0%BE%D1%82%D0%B5%D0%BA%D1%83+%D1%8F%D0%BA%D0%B8%D0%B9+%D0%B4%D0%BE%D0%B4%D0%B0%D1%94+%D1%81%D0%BF%D0%B0%D0%B4%D0%BA%D0%BE%D0%B2%D1%96%D1%81%D1%82%D1%8C+%D0%B2+%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%83+%C2%ABNoAssist%C2%BB+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+HTML%0D%0A10%2CModify+the+WWW+with+login+to+the+%22Calc%22+website+on+the+%22diff+propagation%22+server+for+the+Terminal+project%2C+%2F+%2C%D0%97%D0%BCi%D0%BD%D0%B8%D1%82%D0%B8+WWW+%D0%B7+%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D1%96%D1%94%D1%8E+%D0%B2+%D0%B2%D0%B5%D0%B1-%D1%81%D0%B0%D0%B9%D1%82+%22Calc%22+%D0%BD%D0%B0+%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%96+%22diff+propagation%22+%D0%B4%D0%BB%D1%8F+%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83+Terminal%0D%0A11%2CInstall+the+library+for+the+%22RegExp%22+utility+to+the+%22RedStone%22+system+using+HTML%2C+%2F+%2C%D0%92%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D0%B8+%D0%B1i%D0%B1%D0%BBi%D0%BE%D1%82%D0%B5%D0%BA%D1%83+%D0%B4%D0%BB%D1%8F+%D1%83%D1%82%D0%B8%D0%BB%D1%96%D1%82%D0%B8+%C2%ABRegExp%C2%BB+%D0%B2+%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%83+%C2%ABRedStone%C2%BB+%D0%B2%D0%B8%D0%BA%D0%BE%D1%80%D0%B8%D1%81%D1%82%D0%BE%D0%B2%D1%83%D1%8E%D1%87%D0%B8+HTML%0D%0A12%2CImplement+a+UI+with+login+to+the+%22LDAP%22+website+on+the+%22WWW%22+server+for+the+Calc+project%2C+%2F+%2C%D0%A0%D0%B5%D0%B0%D0%BB%D1%96%D0%B7%D1%83%D0%B2%D0%B0%D1%82%D0%B8+UI+%D0%B7+%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D1%96%D1%94%D1%8E+%D0%B2+%D0%B2%D0%B5%D0%B1-%D1%81%D0%B0%D0%B9%D1%82+%22LDAP%22+%D0%BD%D0%B0+%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D1%96+%22WWW%22+%D0%B4%D0%BB%D1%8F+%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83+Calc%0D%0A --output MyReport.xlsx
```
