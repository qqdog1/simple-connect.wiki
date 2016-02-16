
### SimpleConnect 通訊格式

* 所有訊息以ByteArray傳輸。

----------------------------------------------------------
##### 訊息欄位：
<table>
	<tr>
		<td>BOU</td>
		<td>Length</td>
		<td>OP Code</td>
		<td>Payload</td>
		<td>EOU</td>
	</tr>
	<tr>
	<td>2</td>
		<td>2</td>
		<td>1</td>
		<td>N</td>
		<td>2</td>
	</tr>
</table>

BOU: Begin Of Unit（0xFE0xFE）長度2，以兩個0xFE表示。  
Length: 以Byte 為單位，紀錄OP到Payload欄位長度總和。  
OP Code：Operation Code，以一個Byte表示當下的訊息類型。  
Payload：實際傳輸內容，長度及格式依OP Code(訊息類型)而定。  
EOU：End Of Unit（0xEF0xEF）長度2，以兩個0xEF表示。  

####OP Code：Operation Code
~~L:Login~~  
C:Confirm  
D:Data  
H:HeartBeat  
R:Reject  

-----------------------------------------------------------------

####Reject Code
1. 同一IP同時最大連線數已滿