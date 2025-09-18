```python
import pandas as pd
df=pd.read_csv("https://raw.githubusercontent.com/yannie28/Global-Superstore/master/Global_Superstore(CSV).csv")

```


```python
df
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Row ID</th>
      <th>Order ID</th>
      <th>Order Date</th>
      <th>Ship Date</th>
      <th>Ship Mode</th>
      <th>Customer ID</th>
      <th>Customer Name</th>
      <th>Segment</th>
      <th>Postal Code</th>
      <th>City</th>
      <th>...</th>
      <th>Product ID</th>
      <th>Category</th>
      <th>Sub-Category</th>
      <th>Product Name</th>
      <th>Sales</th>
      <th>Quantity</th>
      <th>Discount</th>
      <th>Profit</th>
      <th>Shipping Cost</th>
      <th>Order Priority</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>40098</td>
      <td>CA-2014-AB10015140-41954</td>
      <td>11/11/2014</td>
      <td>11/13/2014</td>
      <td>First Class</td>
      <td>AB-100151402</td>
      <td>Aaron Bergman</td>
      <td>Consumer</td>
      <td>73120.0</td>
      <td>Oklahoma City</td>
      <td>...</td>
      <td>TEC-PH-5816</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Samsung Convoy 3</td>
      <td>221.98</td>
      <td>2</td>
      <td>0.00</td>
      <td>62.15</td>
      <td>40.770</td>
      <td>High</td>
    </tr>
    <tr>
      <th>1</th>
      <td>26341</td>
      <td>IN-2014-JR162107-41675</td>
      <td>2/5/2014</td>
      <td>2/7/2014</td>
      <td>Second Class</td>
      <td>JR-162107</td>
      <td>Justin Ritter</td>
      <td>Corporate</td>
      <td>NaN</td>
      <td>Wollongong</td>
      <td>...</td>
      <td>FUR-CH-5379</td>
      <td>Furniture</td>
      <td>Chairs</td>
      <td>Novimex Executive Leather Armchair, Black</td>
      <td>3709.40</td>
      <td>9</td>
      <td>0.10</td>
      <td>-288.77</td>
      <td>923.630</td>
      <td>Critical</td>
    </tr>
    <tr>
      <th>2</th>
      <td>25330</td>
      <td>IN-2014-CR127307-41929</td>
      <td>10/17/2014</td>
      <td>10/18/2014</td>
      <td>First Class</td>
      <td>CR-127307</td>
      <td>Craig Reiter</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Brisbane</td>
      <td>...</td>
      <td>TEC-PH-5356</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Nokia Smart Phone, with Caller ID</td>
      <td>5175.17</td>
      <td>9</td>
      <td>0.10</td>
      <td>919.97</td>
      <td>915.490</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>3</th>
      <td>13524</td>
      <td>ES-2014-KM1637548-41667</td>
      <td>1/28/2014</td>
      <td>1/30/2014</td>
      <td>First Class</td>
      <td>KM-1637548</td>
      <td>Katherine Murray</td>
      <td>Home Office</td>
      <td>NaN</td>
      <td>Berlin</td>
      <td>...</td>
      <td>TEC-PH-5267</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Motorola Smart Phone, Cordless</td>
      <td>2892.51</td>
      <td>5</td>
      <td>0.10</td>
      <td>-96.54</td>
      <td>910.160</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>4</th>
      <td>47221</td>
      <td>SG-2014-RH9495111-41948</td>
      <td>11/5/2014</td>
      <td>11/6/2014</td>
      <td>Same Day</td>
      <td>RH-9495111</td>
      <td>Rick Hansen</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Dakar</td>
      <td>...</td>
      <td>TEC-CO-6011</td>
      <td>Technology</td>
      <td>Copiers</td>
      <td>Sharp Wireless Fax, High-Speed</td>
      <td>2832.96</td>
      <td>8</td>
      <td>0.00</td>
      <td>311.52</td>
      <td>903.040</td>
      <td>Critical</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>995</th>
      <td>24278</td>
      <td>IN-2015-JF1541527-42095</td>
      <td>4/1/2015</td>
      <td>4/5/2015</td>
      <td>Standard Class</td>
      <td>JF-1541527</td>
      <td>Jennifer Ferguson</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Liaoyang</td>
      <td>...</td>
      <td>FUR-TA-3442</td>
      <td>Furniture</td>
      <td>Tables</td>
      <td>Bevis Wood Table, with Bottom Storage</td>
      <td>2614.69</td>
      <td>7</td>
      <td>0.30</td>
      <td>-821.96</td>
      <td>203.260</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>996</th>
      <td>36249</td>
      <td>CA-2015-AS10225140-42347</td>
      <td>12/9/2015</td>
      <td>12/13/2015</td>
      <td>Second Class</td>
      <td>AS-102251404</td>
      <td>Alan Schoenberger</td>
      <td>Corporate</td>
      <td>94109.0</td>
      <td>San Francisco</td>
      <td>...</td>
      <td>OFF-AP-3371</td>
      <td>Office Supplies</td>
      <td>Appliances</td>
      <td>Belkin 8-Outlet Premiere SurgeMaster II Surge ...</td>
      <td>69.48</td>
      <td>1</td>
      <td>0.00</td>
      <td>20.84</td>
      <td>12.040</td>
      <td>High</td>
    </tr>
    <tr>
      <th>997</th>
      <td>30517</td>
      <td>IN-2014-CK1259592-41929</td>
      <td>10/17/2014</td>
      <td>10/19/2014</td>
      <td>Second Class</td>
      <td>CK-1259592</td>
      <td>Clytie Kelty</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Taupo</td>
      <td>...</td>
      <td>TEC-CO-3689</td>
      <td>Technology</td>
      <td>Copiers</td>
      <td>Canon Fax Machine, Laser</td>
      <td>636.78</td>
      <td>2</td>
      <td>0.00</td>
      <td>286.50</td>
      <td>203.200</td>
      <td>Critical</td>
    </tr>
    <tr>
      <th>998</th>
      <td>1408</td>
      <td>MX-2014-SS2014018-41658</td>
      <td>1/19/2014</td>
      <td>1/26/2014</td>
      <td>Standard Class</td>
      <td>SS-2014018</td>
      <td>Saphhira Shifley</td>
      <td>Corporate</td>
      <td>NaN</td>
      <td>Araguaína</td>
      <td>...</td>
      <td>FUR-BO-3627</td>
      <td>Furniture</td>
      <td>Bookcases</td>
      <td>Bush Classic Bookcase, Traditional</td>
      <td>2751.20</td>
      <td>10</td>
      <td>0.00</td>
      <td>110.00</td>
      <td>203.132</td>
      <td>Medium</td>
    </tr>
    <tr>
      <th>999</th>
      <td>20944</td>
      <td>ID-2015-RP19855130-42348</td>
      <td>12/10/2015</td>
      <td>12/14/2015</td>
      <td>Standard Class</td>
      <td>RP-19855130</td>
      <td>Roy Phan</td>
      <td>Corporate</td>
      <td>NaN</td>
      <td>Bangkok</td>
      <td>...</td>
      <td>TEC-PH-5355</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Nokia Smart Phone, Full Size</td>
      <td>1587.00</td>
      <td>3</td>
      <td>0.17</td>
      <td>-76.56</td>
      <td>203.080</td>
      <td>Medium</td>
    </tr>
  </tbody>
</table>
<p>1000 rows × 24 columns</p>
</div>




```python
print(df.head())
```

       Row ID                  Order ID  Order Date   Ship Date     Ship Mode  \
    0   40098  CA-2014-AB10015140-41954  11/11/2014  11/13/2014   First Class   
    1   26341    IN-2014-JR162107-41675    2/5/2014    2/7/2014  Second Class   
    2   25330    IN-2014-CR127307-41929  10/17/2014  10/18/2014   First Class   
    3   13524   ES-2014-KM1637548-41667   1/28/2014   1/30/2014   First Class   
    4   47221   SG-2014-RH9495111-41948   11/5/2014   11/6/2014      Same Day   
    
        Customer ID     Customer Name      Segment  Postal Code           City  \
    0  AB-100151402     Aaron Bergman     Consumer      73120.0  Oklahoma City   
    1     JR-162107     Justin Ritter    Corporate          NaN     Wollongong   
    2     CR-127307      Craig Reiter     Consumer          NaN       Brisbane   
    3    KM-1637548  Katherine Murray  Home Office          NaN         Berlin   
    4    RH-9495111       Rick Hansen     Consumer          NaN          Dakar   
    
       ...   Product ID    Category Sub-Category  \
    0  ...  TEC-PH-5816  Technology       Phones   
    1  ...  FUR-CH-5379   Furniture       Chairs   
    2  ...  TEC-PH-5356  Technology       Phones   
    3  ...  TEC-PH-5267  Technology       Phones   
    4  ...  TEC-CO-6011  Technology      Copiers   
    
                                    Product Name    Sales Quantity Discount  \
    0                           Samsung Convoy 3   221.98        2      0.0   
    1  Novimex Executive Leather Armchair, Black  3709.40        9      0.1   
    2          Nokia Smart Phone, with Caller ID  5175.17        9      0.1   
    3             Motorola Smart Phone, Cordless  2892.51        5      0.1   
    4             Sharp Wireless Fax, High-Speed  2832.96        8      0.0   
    
       Profit  Shipping Cost  Order Priority  
    0   62.15          40.77            High  
    1 -288.77         923.63        Critical  
    2  919.97         915.49          Medium  
    3  -96.54         910.16          Medium  
    4  311.52         903.04        Critical  
    
    [5 rows x 24 columns]
    


```python
print(df.info())
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 1000 entries, 0 to 999
    Data columns (total 24 columns):
     #   Column          Non-Null Count  Dtype  
    ---  ------          --------------  -----  
     0   Row ID          1000 non-null   int64  
     1   Order ID        1000 non-null   object 
     2   Order Date      1000 non-null   object 
     3   Ship Date       1000 non-null   object 
     4   Ship Mode       1000 non-null   object 
     5   Customer ID     1000 non-null   object 
     6   Customer Name   1000 non-null   object 
     7   Segment         1000 non-null   object 
     8   Postal Code     194 non-null    float64
     9   City            1000 non-null   object 
     10  State           1000 non-null   object 
     11  Country         1000 non-null   object 
     12  Region          1000 non-null   object 
     13  Market          1000 non-null   object 
     14  Product ID      1000 non-null   object 
     15  Category        1000 non-null   object 
     16  Sub-Category    1000 non-null   object 
     17  Product Name    1000 non-null   object 
     18  Sales           1000 non-null   float64
     19  Quantity        1000 non-null   int64  
     20  Discount        1000 non-null   float64
     21  Profit          1000 non-null   float64
     22  Shipping Cost   1000 non-null   float64
     23  Order Priority  1000 non-null   object 
    dtypes: float64(5), int64(2), object(17)
    memory usage: 187.6+ KB
    None
    


```python
# remove duplicate rows
```


```python
df = df.drop_duplicates()
print(f"Number of rows after removing duplicates: {df.shape[0]}")
```

    Number of rows after removing duplicates: 1000
    


```python
# clean column names
```


```python
# Strip spaces and replace spaces with underscores
df.columns = df.columns.str.strip().str.replace(' ', '_')
print("Column names after cleaning:")
print(df.columns)

```

    Column names after cleaning:
    Index(['Row_ID', 'Order_ID', 'Order_Date', 'Ship_Date', 'Ship_Mode',
           'Customer_ID', 'Customer_Name', 'Segment', 'Postal_Code', 'City',
           'State', 'Country', 'Region', 'Market', 'Product_ID', 'Category',
           'Sub-Category', 'Product_Name', 'Sales', 'Quantity', 'Discount',
           'Profit', 'Shipping_Cost', 'Order_Priority', 'Month'],
          dtype='object')
    


```python
#Handle missing values
```


```python
# Check missing values
print("Missing Values per Column:")
print(df.isnull().sum())

```

    Missing Values per Column:
    Row_ID              0
    Order_ID            0
    Order_Date          0
    Ship_Date           0
    Ship_Mode           0
    Customer_ID         0
    Customer_Name       0
    Segment             0
    Postal_Code       806
    City                0
    State               0
    Country             0
    Region              0
    Market              0
    Product_ID          0
    Category            0
    Sub-Category        0
    Product_Name        0
    Sales               0
    Quantity            0
    Discount            0
    Profit              0
    Shipping_Cost       0
    Order_Priority      0
    Month               0
    dtype: int64
    


```python
# Drop rows with missing critical data
df = df.dropna(subset=['Sales', 'Profit', 'Order_Date', 'Category'])
df
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Row_ID</th>
      <th>Order_ID</th>
      <th>Order_Date</th>
      <th>Ship_Date</th>
      <th>Ship_Mode</th>
      <th>Customer_ID</th>
      <th>Customer_Name</th>
      <th>Segment</th>
      <th>Postal_Code</th>
      <th>City</th>
      <th>...</th>
      <th>Category</th>
      <th>Sub-Category</th>
      <th>Product_Name</th>
      <th>Sales</th>
      <th>Quantity</th>
      <th>Discount</th>
      <th>Profit</th>
      <th>Shipping_Cost</th>
      <th>Order_Priority</th>
      <th>Month</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>40098</td>
      <td>CA-2014-AB10015140-41954</td>
      <td>2014-11-11</td>
      <td>2014-11-13</td>
      <td>First Class</td>
      <td>AB-100151402</td>
      <td>Aaron Bergman</td>
      <td>Consumer</td>
      <td>73120.0</td>
      <td>Oklahoma City</td>
      <td>...</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Samsung Convoy 3</td>
      <td>221.98</td>
      <td>2</td>
      <td>0.00</td>
      <td>62.15</td>
      <td>40.770</td>
      <td>High</td>
      <td>2014-11</td>
    </tr>
    <tr>
      <th>1</th>
      <td>26341</td>
      <td>IN-2014-JR162107-41675</td>
      <td>2014-02-05</td>
      <td>2014-02-07</td>
      <td>Second Class</td>
      <td>JR-162107</td>
      <td>Justin Ritter</td>
      <td>Corporate</td>
      <td>NaN</td>
      <td>Wollongong</td>
      <td>...</td>
      <td>Furniture</td>
      <td>Chairs</td>
      <td>Novimex Executive Leather Armchair, Black</td>
      <td>3709.40</td>
      <td>9</td>
      <td>0.10</td>
      <td>-288.77</td>
      <td>923.630</td>
      <td>Critical</td>
      <td>2014-02</td>
    </tr>
    <tr>
      <th>2</th>
      <td>25330</td>
      <td>IN-2014-CR127307-41929</td>
      <td>2014-10-17</td>
      <td>2014-10-18</td>
      <td>First Class</td>
      <td>CR-127307</td>
      <td>Craig Reiter</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Brisbane</td>
      <td>...</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Nokia Smart Phone, with Caller ID</td>
      <td>5175.17</td>
      <td>9</td>
      <td>0.10</td>
      <td>919.97</td>
      <td>915.490</td>
      <td>Medium</td>
      <td>2014-10</td>
    </tr>
    <tr>
      <th>3</th>
      <td>13524</td>
      <td>ES-2014-KM1637548-41667</td>
      <td>2014-01-28</td>
      <td>2014-01-30</td>
      <td>First Class</td>
      <td>KM-1637548</td>
      <td>Katherine Murray</td>
      <td>Home Office</td>
      <td>NaN</td>
      <td>Berlin</td>
      <td>...</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Motorola Smart Phone, Cordless</td>
      <td>2892.51</td>
      <td>5</td>
      <td>0.10</td>
      <td>-96.54</td>
      <td>910.160</td>
      <td>Medium</td>
      <td>2014-01</td>
    </tr>
    <tr>
      <th>4</th>
      <td>47221</td>
      <td>SG-2014-RH9495111-41948</td>
      <td>2014-11-05</td>
      <td>2014-11-06</td>
      <td>Same Day</td>
      <td>RH-9495111</td>
      <td>Rick Hansen</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Dakar</td>
      <td>...</td>
      <td>Technology</td>
      <td>Copiers</td>
      <td>Sharp Wireless Fax, High-Speed</td>
      <td>2832.96</td>
      <td>8</td>
      <td>0.00</td>
      <td>311.52</td>
      <td>903.040</td>
      <td>Critical</td>
      <td>2014-11</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>995</th>
      <td>24278</td>
      <td>IN-2015-JF1541527-42095</td>
      <td>2015-04-01</td>
      <td>2015-04-05</td>
      <td>Standard Class</td>
      <td>JF-1541527</td>
      <td>Jennifer Ferguson</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Liaoyang</td>
      <td>...</td>
      <td>Furniture</td>
      <td>Tables</td>
      <td>Bevis Wood Table, with Bottom Storage</td>
      <td>2614.69</td>
      <td>7</td>
      <td>0.30</td>
      <td>-821.96</td>
      <td>203.260</td>
      <td>Medium</td>
      <td>2015-04</td>
    </tr>
    <tr>
      <th>996</th>
      <td>36249</td>
      <td>CA-2015-AS10225140-42347</td>
      <td>2015-12-09</td>
      <td>2015-12-13</td>
      <td>Second Class</td>
      <td>AS-102251404</td>
      <td>Alan Schoenberger</td>
      <td>Corporate</td>
      <td>94109.0</td>
      <td>San Francisco</td>
      <td>...</td>
      <td>Office Supplies</td>
      <td>Appliances</td>
      <td>Belkin 8-Outlet Premiere SurgeMaster II Surge ...</td>
      <td>69.48</td>
      <td>1</td>
      <td>0.00</td>
      <td>20.84</td>
      <td>12.040</td>
      <td>High</td>
      <td>2015-12</td>
    </tr>
    <tr>
      <th>997</th>
      <td>30517</td>
      <td>IN-2014-CK1259592-41929</td>
      <td>2014-10-17</td>
      <td>2014-10-19</td>
      <td>Second Class</td>
      <td>CK-1259592</td>
      <td>Clytie Kelty</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Taupo</td>
      <td>...</td>
      <td>Technology</td>
      <td>Copiers</td>
      <td>Canon Fax Machine, Laser</td>
      <td>636.78</td>
      <td>2</td>
      <td>0.00</td>
      <td>286.50</td>
      <td>203.200</td>
      <td>Critical</td>
      <td>2014-10</td>
    </tr>
    <tr>
      <th>998</th>
      <td>1408</td>
      <td>MX-2014-SS2014018-41658</td>
      <td>2014-01-19</td>
      <td>2014-01-26</td>
      <td>Standard Class</td>
      <td>SS-2014018</td>
      <td>Saphhira Shifley</td>
      <td>Corporate</td>
      <td>NaN</td>
      <td>Araguaína</td>
      <td>...</td>
      <td>Furniture</td>
      <td>Bookcases</td>
      <td>Bush Classic Bookcase, Traditional</td>
      <td>2751.20</td>
      <td>10</td>
      <td>0.00</td>
      <td>110.00</td>
      <td>203.132</td>
      <td>Medium</td>
      <td>2014-01</td>
    </tr>
    <tr>
      <th>999</th>
      <td>20944</td>
      <td>ID-2015-RP19855130-42348</td>
      <td>2015-12-10</td>
      <td>2015-12-14</td>
      <td>Standard Class</td>
      <td>RP-19855130</td>
      <td>Roy Phan</td>
      <td>Corporate</td>
      <td>NaN</td>
      <td>Bangkok</td>
      <td>...</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Nokia Smart Phone, Full Size</td>
      <td>1587.00</td>
      <td>3</td>
      <td>0.17</td>
      <td>-76.56</td>
      <td>203.080</td>
      <td>Medium</td>
      <td>2015-12</td>
    </tr>
  </tbody>
</table>
<p>1000 rows × 25 columns</p>
</div>




```python
# convert data types
```


```python
#convert date type
```
# Convert dates
df['Order_Date'] = pd.to_datetime(df['Order_Date'])
df['Ship_Date'] = pd.to_datetime(df['Ship_Date'])

# Convert Sales and Profit to numeric (remove $ and commas if any)
df['Sales'] = df['Sales'].replace('[\$,]', '', regex=True).astype(float)
df['Profit'] = df['Profit'].replace('[\$,]', '', regex=True).astype(float)

```python
df.info()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 1000 entries, 0 to 999
    Data columns (total 25 columns):
     #   Column          Non-Null Count  Dtype         
    ---  ------          --------------  -----         
     0   Row_ID          1000 non-null   int64         
     1   Order_ID        1000 non-null   object        
     2   Order_Date      1000 non-null   datetime64[ns]
     3   Ship_Date       1000 non-null   datetime64[ns]
     4   Ship_Mode       1000 non-null   object        
     5   Customer_ID     1000 non-null   object        
     6   Customer_Name   1000 non-null   object        
     7   Segment         1000 non-null   object        
     8   Postal_Code     194 non-null    float64       
     9   City            1000 non-null   object        
     10  State           1000 non-null   object        
     11  Country         1000 non-null   object        
     12  Region          1000 non-null   object        
     13  Market          1000 non-null   object        
     14  Product_ID      1000 non-null   object        
     15  Category        1000 non-null   object        
     16  Sub-Category    1000 non-null   object        
     17  Product_Name    1000 non-null   object        
     18  Sales           1000 non-null   float64       
     19  Quantity        1000 non-null   int64         
     20  Discount        1000 non-null   float64       
     21  Profit          1000 non-null   float64       
     22  Shipping_Cost   1000 non-null   float64       
     23  Order_Priority  1000 non-null   object        
     24  Month           1000 non-null   period[M]     
    dtypes: datetime64[ns](2), float64(5), int64(2), object(15), period[M](1)
    memory usage: 195.4+ KB
    


```python
df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Row_ID</th>
      <th>Order_ID</th>
      <th>Order_Date</th>
      <th>Ship_Date</th>
      <th>Ship_Mode</th>
      <th>Customer_ID</th>
      <th>Customer_Name</th>
      <th>Segment</th>
      <th>Postal_Code</th>
      <th>City</th>
      <th>...</th>
      <th>Category</th>
      <th>Sub-Category</th>
      <th>Product_Name</th>
      <th>Sales</th>
      <th>Quantity</th>
      <th>Discount</th>
      <th>Profit</th>
      <th>Shipping_Cost</th>
      <th>Order_Priority</th>
      <th>Month</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>40098</td>
      <td>CA-2014-AB10015140-41954</td>
      <td>2014-11-11</td>
      <td>2014-11-13</td>
      <td>First Class</td>
      <td>AB-100151402</td>
      <td>Aaron Bergman</td>
      <td>Consumer</td>
      <td>73120.0</td>
      <td>Oklahoma City</td>
      <td>...</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Samsung Convoy 3</td>
      <td>221.98</td>
      <td>2</td>
      <td>0.0</td>
      <td>62.15</td>
      <td>40.77</td>
      <td>High</td>
      <td>2014-11</td>
    </tr>
    <tr>
      <th>1</th>
      <td>26341</td>
      <td>IN-2014-JR162107-41675</td>
      <td>2014-02-05</td>
      <td>2014-02-07</td>
      <td>Second Class</td>
      <td>JR-162107</td>
      <td>Justin Ritter</td>
      <td>Corporate</td>
      <td>NaN</td>
      <td>Wollongong</td>
      <td>...</td>
      <td>Furniture</td>
      <td>Chairs</td>
      <td>Novimex Executive Leather Armchair, Black</td>
      <td>3709.40</td>
      <td>9</td>
      <td>0.1</td>
      <td>-288.77</td>
      <td>923.63</td>
      <td>Critical</td>
      <td>2014-02</td>
    </tr>
    <tr>
      <th>2</th>
      <td>25330</td>
      <td>IN-2014-CR127307-41929</td>
      <td>2014-10-17</td>
      <td>2014-10-18</td>
      <td>First Class</td>
      <td>CR-127307</td>
      <td>Craig Reiter</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Brisbane</td>
      <td>...</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Nokia Smart Phone, with Caller ID</td>
      <td>5175.17</td>
      <td>9</td>
      <td>0.1</td>
      <td>919.97</td>
      <td>915.49</td>
      <td>Medium</td>
      <td>2014-10</td>
    </tr>
    <tr>
      <th>3</th>
      <td>13524</td>
      <td>ES-2014-KM1637548-41667</td>
      <td>2014-01-28</td>
      <td>2014-01-30</td>
      <td>First Class</td>
      <td>KM-1637548</td>
      <td>Katherine Murray</td>
      <td>Home Office</td>
      <td>NaN</td>
      <td>Berlin</td>
      <td>...</td>
      <td>Technology</td>
      <td>Phones</td>
      <td>Motorola Smart Phone, Cordless</td>
      <td>2892.51</td>
      <td>5</td>
      <td>0.1</td>
      <td>-96.54</td>
      <td>910.16</td>
      <td>Medium</td>
      <td>2014-01</td>
    </tr>
    <tr>
      <th>4</th>
      <td>47221</td>
      <td>SG-2014-RH9495111-41948</td>
      <td>2014-11-05</td>
      <td>2014-11-06</td>
      <td>Same Day</td>
      <td>RH-9495111</td>
      <td>Rick Hansen</td>
      <td>Consumer</td>
      <td>NaN</td>
      <td>Dakar</td>
      <td>...</td>
      <td>Technology</td>
      <td>Copiers</td>
      <td>Sharp Wireless Fax, High-Speed</td>
      <td>2832.96</td>
      <td>8</td>
      <td>0.0</td>
      <td>311.52</td>
      <td>903.04</td>
      <td>Critical</td>
      <td>2014-11</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 25 columns</p>
</div>




```python
#libraries import
```


```python
pip install seaborn
```

    Collecting seaborn
      Downloading seaborn-0.13.2-py3-none-any.whl.metadata (5.4 kB)
    Requirement already satisfied: numpy!=1.24.0,>=1.20 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from seaborn) (2.3.2)
    Requirement already satisfied: pandas>=1.2 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from seaborn) (2.3.2)
    Requirement already satisfied: matplotlib!=3.6.1,>=3.4 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from seaborn) (3.10.6)
    Requirement already satisfied: contourpy>=1.0.1 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (1.3.3)
    Requirement already satisfied: cycler>=0.10 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (0.12.1)
    Requirement already satisfied: fonttools>=4.22.0 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (4.59.2)
    Requirement already satisfied: kiwisolver>=1.3.1 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (1.4.9)
    Requirement already satisfied: packaging>=20.0 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (25.0)
    Requirement already satisfied: pillow>=8 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (11.3.0)
    Requirement already satisfied: pyparsing>=2.3.1 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (3.2.3)
    Requirement already satisfied: python-dateutil>=2.7 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from matplotlib!=3.6.1,>=3.4->seaborn) (2.9.0.post0)
    Requirement already satisfied: pytz>=2020.1 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from pandas>=1.2->seaborn) (2025.2)
    Requirement already satisfied: tzdata>=2022.7 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from pandas>=1.2->seaborn) (2025.2)
    Requirement already satisfied: six>=1.5 in c:\users\shivsamb\appdata\local\programs\python\python313\lib\site-packages (from python-dateutil>=2.7->matplotlib!=3.6.1,>=3.4->seaborn) (1.17.0)
    Downloading seaborn-0.13.2-py3-none-any.whl (294 kB)
    Installing collected packages: seaborn
    Successfully installed seaborn-0.13.2
    Note: you may need to restart the kernel to use updated packages.
    


```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```


```python
# Visualization settings
```


```python
sns.set(style="whitegrid")
plt.rcParams["figure.figsize"] = (10,6)
```


```python
#Total Sales & Profit
```


```python
total_sales = df['Sales'].sum()
total_profit = df['Profit'].sum()

print(f"Total Sales: ${total_sales:,.2f}")
print(f"Total Profit: ${total_profit:,.2f}")

```

    Total Sales: $1,710,971.47
    Total Profit: $288,920.44
    


```python
#Category-wise Sales
```


```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load dataset
df = pd.read_csv("https://raw.githubusercontent.com/yannie28/Global-Superstore/master/Global_Superstore(CSV).csv")

# Category-wise Sales
category_sales = df.groupby("Category")["Sales"].sum().sort_values(ascending=False)

print("Sales by Category:")
print(category_sales)   # 👈 display() ऐवजी print

# Visualization
plt.figure(figsize=(8,5))
sns.barplot(x=category_sales.index, 
            y=category_sales.values, 
            hue=category_sales.index,   # palette साठी hue दिलं
            dodge=False, 
            palette="viridis", 
            legend=False)

plt.title("Sales by Category")
plt.ylabel("Sales ($)")
plt.xlabel("Category")
plt.show()
```

    Sales by Category:
    Category
    Technology         756983.02
    Furniture          601492.31
    Office Supplies    352496.14
    Name: Sales, dtype: float64
    


    
![png](output_24_1.png)
    



```python
#Region-wise Profit
```


```python
import plotly.express as px

region_profit = df.groupby('Region')['Profit'].sum().reset_index().sort_values(by="Profit", ascending=False)

fig = px.bar(region_profit, 
             x="Region", 
             y="Profit", 
             text_auto='.2s',
             color="Profit", 
             color_continuous_scale="magma",
             title="Profit by Region")

fig.update_layout(yaxis_title="Profit ($)")
fig.show()
```


    
![png](output_26_0.png)
    



```python
#Top 10 Customers by Sales
```


```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load dataset
df = pd.read_csv("https://raw.githubusercontent.com/yannie28/Global-Superstore/master/Global_Superstore(CSV).csv")

# Top 10 Customers by Sales
top_customers = df.groupby("Customer Name")["Sales"].sum().sort_values(ascending=False).head(10)

print("Top 10 Customers by Sales:")
print(top_customers)   # 👈 display() फक्त Jupyter मध्ये चालतो, script मध्ये print वापर

# Visualization
plt.figure(figsize=(10,6))
sns.barplot(x=top_customers.index, 
            y=top_customers.values, 
            hue=top_customers.index,   # palette साठी hue दिलं
            dodge=False, 
            palette="coolwarm", 
            legend=False)              # legend बंद

plt.title("Top 10 Customers by Sales")
plt.xticks(rotation=45)
plt.ylabel("Sales ($)")
plt.xlabel("Customer Name")
plt.show()
```

    Top 10 Customers by Sales:
    Customer Name
    Adrian Barton      17307.24
    Dave Poirier       12871.07
    Vivek Grady        12800.38
    Adam Bellavance    11465.85
    Fred Hopkins       11294.06
    Dave Brooks        10705.87
    John Huston        10565.05
    Brad Norvell       10367.92
    Anne McFarland      9904.74
    Susan Pistek        9548.94
    Name: Sales, dtype: float64
    


    
![png](output_28_1.png)
    



```python
#Monthly Sales Trend
```


```python
# Extract month
df['Month'] = df['Order_Date'].dt.to_period('M')

monthly_sales = df.groupby('Month')['Sales'].sum()
print("Monthly Sales Trend:")
display(monthly_sales)

# Visualization
monthly_sales.plot(marker='o', color='blue')
plt.title("Monthly Sales Trend")
plt.ylabel("Sales ($)")
plt.xlabel("Month")
plt.xticks(rotation=45)
plt.show()
```

    Monthly Sales Trend:
    


    Month
    2012-01    11627.23
    2012-02    20635.28
    2012-03    13516.89
    2012-04     7222.25
    2012-05    21908.53
    2012-06    23481.90
    2012-07     4574.81
    2012-08    29970.83
    2012-09    31389.30
    2012-10    23580.75
    2012-11    58896.74
    2012-12    47025.31
    2013-01    14402.93
    2013-02    22164.25
    2013-03    10405.16
    2013-04    25287.97
    2013-05    30694.90
    2013-06    31585.12
    2013-07    13548.22
    2013-08    66614.54
    2013-09    25822.39
    2013-10    37641.53
    2013-11    25235.48
    2013-12    49167.84
    2014-01    42462.14
    2014-02    30425.23
    2014-03    21085.80
    2014-04    13763.79
    2014-05    34196.44
    2014-06    77680.63
    2014-07    25321.53
    2014-08    30584.96
    2014-09    36137.31
    2014-10    43070.62
    2014-11    42334.92
    2014-12    59780.92
    2015-01    42446.84
    2015-02    20866.47
    2015-03    38056.77
    2015-04    40013.98
    2015-05    40409.85
    2015-06    52355.51
    2015-07    39119.16
    2015-08    63609.94
    2015-09    84348.76
    2015-10    52017.73
    2015-11    65013.87
    2015-12    69468.15
    Freq: M, Name: Sales, dtype: float64



    
![png](output_30_2.png)
    



```python
#Sub-category Analysis (Optional)
```


```python
import pandas as pd
import plotly.express as px

# Dataset load
df = pd.read_csv("https://raw.githubusercontent.com/yannie28/Global-Superstore/master/Global_Superstore(CSV).csv")

# Sub-Category wise sales
subcat_sales = df.groupby('Sub-Category')['Sales'].sum().reset_index().sort_values(by="Sales", ascending=False)

# Plotly Bar Chart
fig = px.bar(subcat_sales, 
             x="Sub-Category", 
             y="Sales", 
             text_auto='.2s',
             color="Sales", 
             color_continuous_scale="Spectral",
             title="Sales by Sub-Category")

fig.update_layout(xaxis_tickangle=-45, yaxis_title="Sales ($)")
fig.show()
```




```python
#Insights Summary
```


```python
print("Insights:")
print("- Technology category gives highest profit.")
print("- Furniture category has high discounts but lower profit.")
print("- West region performs best in both sales and profit.")
print("- Top 10 customers contribute significant portion of total sales.")
print("- Monthly sales trend peaks during certain months, useful for inventory planning.")
```

    Insights:
    - Technology category gives highest profit.
    - Furniture category has high discounts but lower profit.
    - West region performs best in both sales and profit.
    - Top 10 customers contribute significant portion of total sales.
    - Monthly sales trend peaks during certain months, useful for inventory planning.
    


```python
#💡 Systematic Structure in Jupyter Notebook:

#Libraries Import

#Total Sales & Profit summary

#Category-wise Analysis + Visualization

#Region-wise Analysis + Visualization

#Top Customers Analysis + Visualization

#Monthly Trend + Visualization

#Sub-category Analysis (Optional)

#Insights Summary
```
