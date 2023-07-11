# Mobile SDK

Easily integrate native, in-app mobile payments right into your Android or iOS app by using the Amazon Payment Services mobile SDK. <br>

When you integrate in-app payment processing your customers no longer need to follow the time-consuming and complex route of redirection to a mobile browser to pay.<br>

Our pre-packaged SDKs require less development effort and skills compared to custom-coding your own in-app payment experience.<br>

<a style="color:rgb(0, 150, 57)" target="_blank" href="https://paymentservices.amazon.com/docs/EN/23b.html">Read more about our mobile SDKs and the mobile SDK integration workflow here.</a>

## Download
Get started by downloading the SDK for Android below. You can also download a comprehensive PDF integration guide for each environment.<br>

<div style="width: 55%;background: #eef3f6; overflow: hidden; box-sizing: border-box; padding:2% 0 2% 2%;">

<div style="width:50%; background: ; float:left;"class="download-container">

   <a style=" cursor: pointer; color: #10984B; font-size: 12px; font-weight:bold; text-shadow: 0px 1px 0px #fff; text-decoration: none;" href="lib/FORTSDKv1.8.zip">
    <img style="float:left; margin-right: .5em;"width="32" src="images/android-logo.png" alt="" />
    <span style="line-height: 225%;">Download SDK 1.8 for Android</span>
   </a>

   <a style=" margin-top: 1.5em; display:block; cursor: pointer; color: #10984B; font-size: 12px; font-weight:bold; text-shadow: 0px 1px 0px #fff; text-decoration: none;" href='../../../pdf/Android_Merchant_Integration_Guide_v3.6.2.pdf' target="_blank">
   <img style="float:left; margin-right: .5em;"width="32" src="images/book-icon.png" alt="" />
    <span style="line-height: 225%;"> Android SDK Integration Guide</span>
    </a>
</div>
<div style="width:50%; background: ;  float:left; class="download-container">
</div>

</div>

## API authentication tokens for the Mobile SDK
   A unique mobile SDK authentication token is required for every request sent to the SDK. You use the mobile SDK authentication token every time you process a payment operation through the mobile SDK.

<aside class="notice">
Note that a unique authentication token must be created for each transaction. Each authentication token has a limited lifespan of just one hour. The authentication token will expire after an hour if no new request is sent from the same device.
</aside>

<aside class="notice">
Creating and initiating a mobile SDK authentication token is the responsibility of your app.
</aside>



### SDK authentication token URLs

   **Test Environment URL:**

   https://sbpaymentservices.payfort.com/FortAPI/paymentApi


   **Production Environment URL:**

   https://paymentservices.payfort.com/FortAPI/paymentApi



### Parameters Submission Type

    REST POST request using JSON.



### SDK authentication token - request

**Include the following parameters in the request you will send to the Amazon Payment Services SDK:**

ATTRIBUTES     | Description
-------------- | ---------
**service_command** <br> Alpha <br> Mandatory <br> max: 20 | Command. <br> Possible/ expected values: SDK_TOKEN <br> Special characters: _ |
**access_code** <br> Alphanumeric <br> Mandatory <br> Max: 20   | Access code. <br> Example: zx0IPmPy5jp1vAz8Kpg7 |
**merchant_identifier** <br> Alphanumeric <br> Mandatory <br> Max: 20   | The ID of the Merchant. <br> Example: CycHZxVj |
**language** <br> Alpha <br> Mandatory <br> Max: 2   | The checkout page and messages language. <br> Possible/ expected values: en/ ar  |
**device_id** <br> Alphanumeric <br> Mandatory <br> Max: 100   | A unique device identifier. <br> Example: ffffffff-a9fa-0b44-7b27-29e70033c587 <br> Special characters: -  |
**signature** <br> Alphanumeric <br> Mandatory <br> Max: 200   | A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br> Example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a |


### SDK authentication token - response

**The following parameters will be returned in the Amazon Payment Services SDK response:**

ATTRIBUTES     | Description
-------------- | ---------
**service_command** <br> Alpha <br> Max: 20   | Command. <br> Possible/ expected values: SDK_TOKEN |
**access_code** <br> Alphanumeric <br> Max: 20   | Access code. <br> Example: zx0IPmPy5jp1vAz8Kpg7 |
**merchant_identifier** <br> Alphanumeric <br> Max: 20   | The ID of the Merchant. <br> Example: CycHZxVj |
**language** <br> Alpha <br> Max: 2   | The checkout page and messages language. <br> Possible/ expected values: en/ ar |
**device_id** <br> Alphanumeric <br> Max: 100| A unique device identifier. <br> Example: ffffffff-a9fa-0b44-7b27-29e70033c587  |
**signature** <br> Alphanumeric <br> Max: 200   | A string hashed using the Secure Hash Algorithm. Please refer to section <a style="color:rgb(0, 150, 57)" href="#signature" target='_blank'>Signature</a> <br> Example: 7cad05f0212ed933c9a5d5dffa31661acf2c827a |
**sdk_token** <br> Alphanumeric <br> Max: 100   | An SDK Token to enable using the Amazon Payment Services Mobile SDK. <br> Example: dwp78q3 |
**response_message** <br> Alphanumeric <br> Max: 150   | Message description of the response code. It returns according to the request language. <br> Possible/ expected values: Please refer to section <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a> |
**response_code** <br> Numeric <br> Max: 5   | Response Code carries the value of our system's response. *The code consists of five digits, the first 2 digits represent the response <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>status</a>, and the last 3 digits represent the response <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a>. <br> Example: 20064 |
**status** <br> Numeric <br> Max: 2   | A two-digit numeric value that indicates the status of the transaction. <br> Possible/ expected values: Please refer to section <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>statuses</a>  |


<aside class="notice">
Remember - Every parameter the Merchant sends in the Request should be received by the Merchant in the Response -even the optional ones-.
</aside>



## Integrating the Android SDK
   To process a transaction using the Android mobile SDK, you must create a mobile SDK authentication token. Please refer to the section <a style="color:rgb(0, 150, 57)" href="#api-authentication-tokens-for-the-mobile-sdk" target='_blank'>Create a mobile SDK authentication token</a>. Next, proceed through the following sections.


###	Important facts about the Android SDK

The Amazon Payment Services Android SDK supports devices running Android 4.1.x and later (API level 16). In other words, Android Ice Cream Sandwich or higher is supported. This release supports Android Pie API 28. The mobile SDK supports both English and Arabic.<br>

Portrait orientation is the only supported screen orientation. The Amazon Payment Services Android mobile SDK does not support landscape orientation.<br>

Note that the Android mobile SDK does not offer the same range of payment options as our web-based integration routes. This version of the Android mobile SDK can only process payments made with ordinary debit or credit cards. The supported payment card payment options are Visa, Mastercard, American Express, Mada, and Meeza.<br>

<a style="color:rgb(0, 150, 57)" target="_blank" href="https://paymentservices.amazon.com/docs/EN/23c.html">You can read more about the Android SDK here.</a>

### IDE Configurations
**To start using the Android mobile SDK, do the following:**

**1.** Extract this <a style="color:rgb(0, 150, 57)" href="lib/FORTSDKv1.8.zip" target='_blank'>folder</a>. <br>
**2.** Download the SDK for Android.<br>
**3.** Unzip the downloaded Android SDK.<br>
**4.** The folder content is as follows: <br>

&nbsp;&nbsp;&nbsp;* Dependencies folder which includes:<br>
     &nbsp;&nbsp;&nbsp;&nbsp; - Eclipse folder: <br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;	**a.**  	.jar files for the SDK dependencies. <br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;	**b.**  	LINKS_README text file that contains a list for sources of the above jars and a <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;list of required libraries to be added as dependencies <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;as well (Manual configuration). <br>
     &nbsp;&nbsp;&nbsp;&nbsp; - AndroidStudio_gradle text file; add the compile command for what your project <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;does not include.

&nbsp;&nbsp;&nbsp;* Res folder which includes: <br>
     &nbsp;&nbsp;&nbsp;&nbsp;	-  	Layout <br>
     &nbsp;&nbsp;&nbsp;&nbsp;	-  	Layout-ar <br>
&nbsp;&nbsp;&nbsp;* FORTSDKv1.6.1.aar-release.


<aside class="notice">
Remember - Please make sure to follow our notes based on the IDE you are using. The steps are different for Android Studio and for Eclipse.
</aside>

<label class="section-header">Android Studio</label>
**To continue the integration, please proceed with the following steps:**<br>
**1.**	Go to File → New → New Module.<br>
**2.**	Select "Import .JAR/.AAR Package" and click next.<br>
**3.**	Enter the path to .aar file and click finish.<br>
**4.** Browse to the dependencies folder and open the “AndroidStudio_gradle” text file.<br>
**5.** Copy and paste the implementation/ api lines that are NOT already supported in your dependency block. (All listed dependencies are &nbsp; required).<br>
**6.** Click the "Sync the project with gradle files" button.<br>
**7.** Clean the project.<br>
**8.** The SDK is now ready for your use.<br>

<label class="section-header">Eclipse</label>
**The integration will include two main steps. For the first step, you need to create a library project by following the below steps:** <br>
**1.** Create a new project (from this time it's called “library project”) in your workspace.<br>
**2.** Do not forget to mark it as library. <br>
**3.** Clear the src folder of the library project. <br>
**4.** Unzip the .aar file. You can rename it to zip and then unzip it or use any tool. <br>
**5.** Copy the classes.jar file to libs folder on the library project. <br>
**6.** Replace the res folder on library project with the res folder of the .aar file. <br>
<br>
<br>

**The project you have created contains almost everything you need. Now let’s start configuring your project to reference this library project by following the below points:** <br>
**1.** In the target project, use the library created in step one (mentioned above) as a dependency. <br>
**2.** Open the AndroidManifest.xml file inside .aar file and make sure to copy everything it takes (permissions, activities,  services, receivers ...) in the AndroidManifest.xml file of the target project. <br>
**3.** Copy the entire contents (if any) inside the assets folder of the .aar file to the assets folder of the target project. <br>
**4.** Copy the entire contents (if any) inside the libs folder of the .aar file to the libs folder of the target project. <br>
**5.** Open the dependencies file → Eclipse, then copy all .jar files and add them to the libs folder of the target project. <br>
**6.** Check if your target project has the project dependencies included in the LINKS_README text file under the LINKS_README  text file under the libraries (Projects/aar). Otherwise use the links included in the previously mentioned file and add them as a dependency project on your target project. <br>
**7.** Clean and rebuild your target project. <br>


### OS Permissions
   The Android mobile SDK requires the following permissions to work properly:


<aside style="background-color:#d8e0e5;background:#d8e0e5 none repeat scroll 0 0">

&lt;uses-permission android:name=&quot;android.permission.INTERNET&quot;/&gt;<br>
&lt;uses-permission android:name=&quot;android.permission.ACCESS_NETWORK_STATE&quot;/&gt;<br>

</aside>

###  Using the Android Mobile SDK
<label class="section-header">Collect the Android Mobile SDK Request</label>
     Please take a look at the **Java model/bean of the Android Mobile SDK request** on the right side of the page.

**The following are the Mobile SDK Call Parameters:**



```java
// FORT Mobile SDK request

public class FortRequest implements Serializable{
private Map<String, Object> requestMap;
private boolean showResponsePage;
public Map<String, Object> getRequestMap() {
   return requestMap;
}
public void setRequestMap(Map<String, Object> requestMap) {
  this.requestMap = requestMap;
}
public boolean isShowResponsePage() {
  return showResponsePage;
}
public void setShowResponsePage(boolean showResponsePage) {
  this.showResponsePage = showResponsePage;
}
}
```


   * The “requestMap” must contain all the parameters of the order/ transaction.
   * “showResponsePage” is the Boolean field where you can determine if you want the Amazon Payment Services response page to be displayed or not.


<label class="section-header">Define a Callback Manager</label>
     Define and initialize an instance of the **FortCallBackManager** in your activity as appears on the right side of the page (Java section):




```java
// FORT Callback Manager Instance

private FortCallBackManager fortCallback = null;
fortCallback = FortCallback.Factory.create();

```


<label class="section-header">Attach the Callback to the Activity</label>
    You need to add the statement that appears on the right side of the page (Java section) to the **onActivityResult** function.



```java
//Callback Statement
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
super.onActivityResult(requestCode, resultCode, data);
fortCallback.onActivityResult(requestCode,resultCode,data);
}

```




<label class="section-header">Call the Android Mobile SDK</label>
    For every transaction that needs to be processed, do the call that appears on the right side of the page and handle the callback methods according to your business flow.<br>



```java
//FORT Mobile SDK Call
FortSdk.getInstance().registerCallback(this,fortRequest,5, fortCallback, showLoading, new FortInterfaces.OnTnxProcessed() {
@Override
public void onCancel(Map<String, Object> requestParamsMap,Map<String, Object> responseMap) {
        //TODO: handle me
    }
@Override
public void onSuccess(Map<String, Object> requestParamsMap, Map<String, Object> fortResponseMap) {
        //TODO: handle me
    }
@Override
public void onFailure(Map<String, Object> requestParamsMap, Map<String, Object> fortResponseMap) {
        //TODO: handle me
    }
@Override
public void onSuccess(Map<String, Object> requestParamsMap, Map<String, Object> fortResponseMap) {
       //TODO: handle me
}
});

```  

The Android Mobile SDK call registers a new callback for a new request. The **registerCallBack** requires the inputs found on the right side of the page (Java section).<br>


```java
//The registerCallBack Request
  public void registerCallback(
  Activity context,
  final FortRequest fortRequest,
  String environment,
  final int requestCode,
  final FortCallBackManager callbackManager,
  boolean showLoading,
  final FortInterfaces.OnTnxProcessed callback)

```



Parameter     | Description
-------------- | ---------
**context**  | Passes the currency activity context. |
**fortRequest** | An instance of the model mentioned in <b>Collect the Android Mobile SDK Request</b> section. |
**environment** | This parameter used to determine whether the request is going to be submitted to the test or production environment. </br> It has two possible values:  </br> -	ENVIRONMENT.TEST </br> -	ENVIRONMENT.PRODUCTION|
**requestCode** | A unique ID for this request. |
**callBackManager** | The instance defined in section <b>Define a Callback Manager</b>. |
**showLoading** | A Boolean flag to show or hide the loading dialog. |
**callback** | A transaction callback listener that overrides the following three callback options: </br> **- onCancel():** called when the user cancels the payment by clicking the back button. </br> **- onSuccess():** called when the transaction is processed successfully. </br> **- onFailure():** called when the transaction is failed.  |



<label class="section-header">Android Mobile SDK Device ID Value</label>
    Please Make sure to use the FortSDK function found on the right side of the page (Java section) to generate the device_id parameter value that must be used for creating the sdk_token from your business security server.


```java
//FortSDK function
String device_id = FortSdk.getDeviceId(this);

```
<aside class="notice">
Remember - The Merchant can choose to display the response page by passing "showResponsePage" value as "True".
</aside>



<label class="section-header">Customizing the Mobile SDK Payment Layout</label>

**We provide you with the res folder that includes the source code of the pages in order to customize the design, themes, etc. You can customize both English and Arabic layouts as needed. However, please take the following tips into consideration:** </br>

&nbsp;**1.** Don’t change the layout name because it's considered an override process. </br>
&nbsp;**2.** Make sure to use all the views that has the ID property in order to avoid the NullPointerException. </br>
&nbsp;**3.** Redesign the view for portrait orientation. Note that Landscape orientation isn't supported. </br>
&nbsp;**4.** You can support as much layout densities as you want. </br>
&nbsp;**5.** Don’t forget to redesign the layout-ar file too (right-to-left). </br>
&nbsp;**6.** Don’t change, rename, or remove onClick functions. </br>

￼
**Our Mobile SDK v 1.6 consists one of the following three main activities design:** </br>
&nbsp;&nbsp;		* activity_cc_payment.xml </br>
&nbsp;&nbsp;		* activity_cc_response.xml </br>
&nbsp;&nbsp;		* activity_init_secure_conn </br>

Every file is available for both English and Arabic alignments; layout and layout-ar.

<aside class="notice">
Remember - The files <u>Hierarchy</u> and <u>Content</u> might change in our SDK’s future versions.
</aside>

**Design Customization Codes:**<br>
The following code was used to customize the way the "Amount" is displayed in the **Standard** Mobile SDK Payment Page:

<aside style="background-color:#d8e0e5;background:#d8e0e5 none repeat scroll 0 0">
&lt;TextView<br/>    android:id=&quot;@+id/amountTV&quot;<br/>    android:layout_width=&quot;match_parent&quot;<br/>    android:layout_height=&quot;@dimen/pf_payment_type_header_height&quot;<br/>    android:background=&quot;@color/pf_light_gray&quot;<br/>    android:gravity=&quot;center_horizontal|center_vertical&quot;<br/>    android:textColor=&quot;@android:color/black&quot;<br/>    android:textSize=&quot;@dimen/pf_15_txt_size&quot; /&gt;<br/>
</aside>

The following code was used to customize the way the "Amount" is displayed in the **Customized** Mobile SDK Payment Page:

<aside style="background-color:#d8e0e5;background:#d8e0e5 none repeat scroll 0 0">
&lt;LinearLayout<br/>    android:layout_width=&quot;match_parent&quot;<br/>    android:layout_height=&quot;wrap_content&quot;<br/>    android:orientation=&quot;horizontal&quot;<br/>    android:padding=&quot;10dp&quot;<br/>    android:background=&quot;@android:color/white&quot;&gt;<br/><br/>&lt;ImageView<br/>        android:layout_width=&quot;40dp&quot;<br/>        android:layout_height=&quot;40dp&quot;<br/>        android:src=&quot;@drawable/merchant_logo&quot;/&gt;<br/><br/>&lt;TextView<br/>        android:fontFamily=&quot;sans-serif-medium&quot;<br/>        android:text=&quot;Merchant name&quot;<br/>        android:layout_margin=&quot;10dp&quot;<br/>        android:textColor=&quot;@android:color/holo_blue_dark&quot;<br/>        android:layout_width=&quot;wrap_content&quot;<br/>        android:layout_gravity=&quot;center_vertical&quot;<br/>        android:layout_height=&quot;wrap_content&quot;<br/>        android:src=&quot;@drawable/merchant_logo&quot;/&gt;<br/><br/>&lt;TextView<br/>        android:id=&quot;@+id/amountTV&quot;<br/>        android:layout_width=&quot;match_parent&quot;<br/>        android:layout_height=&quot;@dimen/pf_payment_type_header_height&quot;<br/>        android:gravity=&quot;right|center_vertical&quot;<br/>        android:textColor=&quot;@android:color/black&quot;<br/>        android:text=&quot;100 UDS&quot;<br/>        android:textSize=&quot;@dimen/pf_15_txt_size&quot; /&gt;<br/><br/>&lt;/LinearLayout&gt;<br/>
</aside>

- As appears in the previous codes, elements with IDs haven't been changed in type or removed. For example: android:id="@+id/amountTV".
- We were able to add static elements such as: **ImageView** element that contains the Merchant's logo, and **TextView** that contains the Merchant's name. <br>
- To sum up, you can add any static elements or redesign the view, while keeping the views' elements used in the Standard layout that hold IDs.<br>

<aside class="notice">
Remember - <br>
 - Make sure to retest your custom design, for example, by showing the error messages on fields and applying the changes to the Arabic layout. (Refer to the points mentioned under the <b>Customizing the Mobile SDK Payment Layout</b> section).<br>
<br>
- The customized XML file should be added to the layout file in the target project (Merchant Application) to override the SDK file.
</aside>


### SDK Operations

The **Android Mobile SDK** allows the Merchant's application to process Authorization and Purchase operations.

<label class="section-header">Operations Request</label>

**Include the following parameters in the Request you will send to the Android SDK:**

ATTRIBUTES     | Description
-------------- | ---------
**command** <br> Alpha <br> Mandatory <br> max: 20 | Command. <br> Possible/ expected values: AUTHORIZATION, PURCHASE |
**merchant_reference** <br> Alphanumeric <br> Mandatory <br> Max: 40   | The Merchant’s unique order number. <br> Example: XYZ9239-yu898 <br> Special characters: - _ .|
**amount** <br> Numeric <br> Mandatory <br> Max: 10   | The transaction's amount. *Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount. <br> Example: 10000 |
**currency** <br> Alpha <br> Mandatory <br> Max: 3   | The currency of the transaction’s amount in ISO code 3. <br> Example: AED |
**language** <br> Alpha <br> Mandatory <br> Max: 2 |  The checkout page and messages language. <br> Possible/ expected values: en/ ar |
**customer_email** <br> Alphanumeric <br> Mandatory <br> Max: 254   | The customer's email. <br> Example: customer@domain.com <br> Special characters: _ - . @ + |
**sdk_token** <br> Alphanumeric <br> Mandatory <br> Max: 100 |  An SDK Token to enable using the Amazon Payment Services Mobile SDK. <br> Example: Dwp78q3 |
**token_name** <br> Alphanumeric <br> Optional <br> Max: 100   | The Token received from the Tokenization process. <br> Example: Op9Vmp <br> Special characters: . @ - _ |
**payment_option** <br> Alpha <br> Optional <br> Max: 10 | Payment option. <br> Possible/ expected values:<br> - MASTERCARD<br> - VISA<br> - AMEX<br> - MADA (for Purchase operations and eci Ecommerce only) Click here to download <a style="color:rgb(0, 150, 57)" href='../../../pdf/mada branding - ecommerce merchant - payment providers.pdf' target="_blank">MADA Branding Document</a><br> - MEEZA (for Purchase operations and ECOMMERCE eci only) |
**eci** <br> Alpha <br> Optional <br> Max: 16 | Ecommerce indicator. <br> Possible/ expected values: ECOMMERCE |
**order_description** <br> Alphanumeric <br> Optional <br> Max: 150 |  A description of the order. <br> Example: iPhone 6-S <br> Special characters: <code> ' </code> / . _ - # : $ **Space** |
**customer_ip** <br> Alphanumeric <br> Optional <br> max: 45 | It holds the customer's IP address. *It's Mandatory, if the fraud service is active. *We support IPv4 and IPv6 as shown in the example below.<br> Example:<br> IPv4 → 192.178.1.10<br> IPv6 → 2001:0db8:3042:0002:5a55:caff:fef6:bdbf <br> Special characters: . : |
**customer_name** <br> Alpha <br> Optional <br> Max: 40 | The customer's name. <br> Example: John Smith <br> Special characters: _ \ / - . <code> ' </code> |
**phone_number** <br> Alphanumeric <br> Optional <br> max: 19 | The customer's phone number. <br> Example: 00962797219966 <br> Special characters: + - ( ) **Space** |
**settlement_reference** <br> Alphanumeric <br> Optional <br> max: 34 | The Merchant submits unique value to Amazon Payment Services. The value is then passed to the  Acquiring bank and displayed to the merchant in the Acquirer settlement file. <br> Example: XYZ9239-yu898 <br> Special characters: - _ .|
**merchant_extra** <br> Alphanumeric <br> Optional <br> Max: 999   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith <br> Special characters: . ; / _ - , <code> ' </code> @|
**merchant_extra1** <br> Alphanumeric <br> Optional <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith <br> Special characters: . ; / _ - , <code> ' </code> @|
**merchant_extra2** <br> Alphanumeric <br> Optional <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith <br> Special characters: . ; / _ - , <code> ' </code> @|
**merchant_extra3** <br> Alphanumeric <br> Optional <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith <br> Special characters: . ; / _ - , <code> ' </code> @|
**merchant_extra4** <br> Alphanumeric <br> Optional <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith <br> Special characters: . ; / _ - , <code> ' </code> @|
**merchant_extra5** <br> Alphanumeric <br> Optional <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith <br> Special characters: . ; / _ - , <code> ' </code> @|



<aside class="notice">
Remember - Before sending the transaction value you must multiply the value by a factor that matches the ISO 4217 specification for that currency. Multiplication is necessary to accommodate decimal values. Each currency’s 3-digit ISO code will have a specification for the number of digits after the decimal separator.<br>

For example: If the transaction value is 500 AED; according to ISO 4217, you should multiply the value with 100 (to accommodate 2 decimal points). You will therefore send an AED 500 purchase amount as a value of 50000.<br>

Another example: If the amount value was 100 JOD; according to ISO 4217, you should multiply the value with 1000 (to accommodate 3 decimal points). You therefore send a JOD 100 purchase amount as a value of 100000.<br>
If your currency has three decimal code according to ISO code 3 , Please be advised that VISA transaction should be rounded to ZERO. Example 0.040 BHD or 0.050 BHD – transactions with decimals other than ZERO (0) will be declined.<br>
</aside>


<label class="section-header">Operations Response</label>

**The following parameters will be returned in the Android SDK Response:**

ATTRIBUTES     | Description
-------------- | ---------
**command** <br> Alpha <br> Max: 20   | Command. <br> Possible/ expected values: AUTHORIZATION, PURCHASE  |
**merchant_reference** <br> Alphanumeric <br> Max: 40   | The Merchant’s unique order number. <br> Example: XYZ9239-yu898  |
**amount** <br> Numeric <br> Max: 10   | The transaction's amount.*Each currency has predefined allowed decimal points that should be taken into consideration when sending the amount. <br> Example: 10000 |
**currency** <br> Alpha <br> Max: 3   | The currency of the transaction’s amount in ISO code 3. <br> Example: AED |
**customer_email** <br> Alphanumeric <br> Max: 254   | The customer's email. <br> Example: customer1@domain.com  |
**fort_id** <br> Numeric <br> Max: 20 | The order's unique reference returned by our system. <br> Example: 149295435400084008  |
**sdk_token** <br> Alphanumeric <br> Max: 100 |  An SDK Token to enable using the Amazon Payment Services Mobile SDK. <br> Example: Dwp78q3 |
**token_name** <br> Alphanumeric <br> max: 100 | The Token received from the Tokenization process. <br> Example: Op9Vmp    |
**payment_option** <br> Alpha <br> Max: 10   | Payment option. <br> Possible/ expected values:<br> - MASTERCARD<br> - VISA<br> - AMEX<br> - MADA (for Purchase operations and eci Ecommerce only) Click here to download <a style="color:rgb(0, 150, 57)" href='../../../pdf/mada branding - ecommerce merchant - payment providers.pdf' target="_blank">MADA Branding Document</a><br> - MEEZA (for Purchase operations and ECOMMERCE eci only) |
**eci** <br> Alpha <br> Max: 16   | The E-commerce indicator. <br> Possible/ expected values: ECOMMERCE    |
**authorization_code** <br> Alphanumeric <br> Max: 100   | The authorization code returned from the 3rd party. <br> Example: P1000000000000372136    |
**order_description** <br> Alphanumeric <br> Max: 150   | It holds the description of the order. <br> Example: iPhone 6-S |
**response_message** <br> Alphanumeric <br> Max: 150   | The message description of the response code; it returns according to the request language. <br> Possible/ expected values: Please refer to section <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a> |
**response_code** <br> Numeric <br> Max: 5   | Response Code carries the value of our system's response. *The code consists of five digits, the first 2 digits represent the response <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>status</a>, and the last 3 digits represent the response <a style="color:rgb(0, 150, 57)" href="#messages" target='_blank'>messages</a>. <br> Example: 20064 |
**customer_ip** <br> Alphanumeric <br> max: 45 | It holds the customer's IP address. *We support IPv4 and IPv6 as shown in the example below.<br> Example:<br> IPv4 → 192.178.1.10<br> IPv6 → 2001:0db8:3042:0002:5a55:caff:fef6:bdbf |
**customer_name** <br> Alpha <br> Max: 40   | The customer's name. <br> Example: John Smith  |
**expiry_date** <br> Numeric <br> Max: 4   | The card's expiry date. <br> Example: 2105  |
**card_number** <br> Numeric <br> Max: 16   | The masked credit card's number. *Only the MEEZA payment option takes 19 digits card number.<br> *AMEX payment option takes 15 digits card number.<br> *Otherwise, they take 16 digits card number. <br> Example: 400555******0001  |
**status** <br> Numeric <br> Max: 2   | A two-digit numeric value that indicates the status of the transaction. <br> Possible/ expected values: Please refer to section <a style="color:rgb(0, 150, 57)" href="#statuses" target='_blank'>statuses</a>      |
**phone_number** <br> Alphanumeric <br> max: 19 | The customer's phone number. <br> Example: 00962797219966 |
**settlement_reference** <br> Alphanumeric <br> max: 34 | The Merchant submits unique value to Amazon Payment Services. The value is then passed to the  Acquiring bank and displayed to the merchant in the Acquirer settlement file. <br> Example: XYZ9239-yu898 |
**merchant_extra** <br> Alphanumeric <br> Max: 999   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith |
**merchant_extra1** <br> Alphanumeric <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith |
**merchant_extra2** <br> Alphanumeric <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith |
**merchant_extra3** <br> Alphanumeric <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith |
**merchant_extra4** <br> Alphanumeric <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith |
**merchant_extra5** <br> Alphanumeric <br> Max: 250   | Extra data sent by merchant. Will be received and sent back as received. Will not be displayed in any report. <br> Example: JohnSmith |


<aside class="notice">
Remember - Every parameter the Merchant sends in the Request should be received by the Merchant in the Response -even the optional ones-.
</aside>


###	Android SDK – Device ID permission

This section helps the developers to understand the need and usage of the permission requested by the Android Payment SDK to generate a unique device ID. <br>

Developers should stay aware of the need for, and the usage of, the permissions requested by the Amazon Payment Services payment SDK to facilitate the generation of a unique device ID.<br>

One goal of the Amazon Payment Services mobile SDK workflow is to acquire a unique ID for the device. It is important to try to generate the device ID based on more than one input: collecting as much information as possible will lead to a highly unique ID.<br>

You might not face this issue through your payment flow. It depends on exactly when you are requesting the getDeviceID function and when you request the permission for the first time.<br>

To avoid the mismatch flow we are suggesting you the following solutions:<br>
*	**Handle the 1st SDK call in the onActivityResults().**<br>
Since The Android SDK is a module running within the main application context the requested permission response will be returned to the merchant context. Once the activity that called geDeviceId for the 1st received a call-back in the onActivityResult() with request code = 222 you can for sure starts the payment flow of creating an SDK authentication token and calling the SDK afterwards.<br>

*	Call getDeviceID on a previous activity or in your application class to make sure that the permission request was triggered before you reach the payment step.<br>


### Sample code

<aside style="background-color:#d8e0e5;background:#d8e0e5 none repeat scroll 0 0">

public class PayFortSdkSample extends Activity {<br/><br/>    private FortCallBackManager fortCallback = null;<br/>    String deviceId = &quot;&quot;, sdkToken = &quot;&quot;;<br/><br/>    @Override<br/>    protected void onCreate(Bundle savedInstanceState) {<br/>        super.onCreate(savedInstanceState);<br/>        setContentView(R.layout.activity_main);<br/><br/>        // create Fort callback instance<br/>        fortCallback = FortCallback.Factory.create();<br/><br/>        // Generating deviceId<br/>        deviceId = FortSdk.getDeviceId(PayFortSdkSample.this);<br/>        Log.d(&quot;DeviceId  &quot;, deviceId);<br/><br/>        // prepare payment request<br/>        FortRequest  fortrequest = new FortRequest();<br/>        fortrequest.setRequestMap(collectRequestMap(&quot;PASS_THE_GENERATED_SDK_TOKEN_<br>HERE&quot;));<br/>        fortrequest.setShowResponsePage(true); // to [display/use] the SDK response page<br/><br/>        // execute payment request<br/>        callSdk(fortrequest);<br/>    }<br/><br/>    private Map&lt;String, Object&gt; collectRequestMap(String sdkToken) {<br/>        Map&lt;String, Object&gt; requestMap = new HashMap&lt;&gt;();<br/>        requestMap.put(&quot;command&quot;, &quot;PURCHASE&quot;);<br/>        requestMap.put(&quot;customer_email&quot;, &quot;Sam@gmail.com&quot;);<br/>        requestMap.put(&quot;currency&quot;, &quot;SAR&quot;);<br/>        requestMap.put(&quot;amount&quot;, &quot;100&quot;);<br/>        requestMap.put(&quot;language&quot;, &quot;en&quot;);<br/>        requestMap.put(&quot;merchant_reference&quot;, &quot;ORD-0000007682&quot;);<br/>        requestMap.put(&quot;customer_name&quot;, &quot;Sam&quot;);<br/>        requestMap.put(&quot;customer_ip&quot;, &quot;172.150.16.10&quot;);<br/>        requestMap.put(&quot;payment_option&quot;, &quot;VISA&quot;);<br/>        requestMap.put(&quot;eci&quot;, &quot;ECOMMERCE&quot;);<br/>        requestMap.put(&quot;order_description&quot;, &quot;DESCRIPTION&quot;);<br/>        requestMap.put(&quot;sdk_token&quot;, sdkToken);<br/>        return requestMap;<br/>    }<br/><br/>    private void callSdk(FortRequest  fortrequest) {<br/><br/>        try {<br/>            FortSdk.getInstance().registerCallback(PayFortSdkSample.this, fortrequest, FortSdk.ENVIRONMENT.TEST, 5, fortCallback, new FortInterfaces.OnTnxProcessed() {<br/>                @Override<br/>                public void onCancel(Map&lt;String, Object&gt; requestParamsMap, Map&lt;String,<br/>                        Object&gt; responseMap) {<br/>                    //TODO: handle me<br/>                    Log.d(&quot;Cancelled &quot;, responseMap.toString());<br/>                }<br/><br/>                @Override<br/>                public void onSuccess(Map&lt;String, Object&gt; requestParamsMap, Map&lt;String,<br/>                        Object&gt; fortResponseMap) {<br/>                    //TODO: handle me<br/>                    Log.i(&quot;Success &quot;, fortResponseMap.toString());<br/>                }<br/><br/>                @Override<br/>                public void onFailure(Map&lt;String, Object&gt; requestParamsMap, Map&lt;String,<br/>                        Object&gt; fortResponseMap) {<br/>                    //TODO: handle me<br/>                    Log.e(&quot;Failure &quot;, fortResponseMap.toString());<br/>                }<br/><br/>            });<br/>        } catch (Exception e) {<br/>            Log.e(&quot;execute Payment&quot;, &quot;call FortSdk&quot;, e);<br/>        }<br/><br/>    }<br/><br/><br/>    @Override<br/>    public void onActivityResult(int requestCode, int resultCode, Intent data) {<br/>        super.onActivityResult(requestCode, resultCode, data);<br/>        fortCallback.onActivityResult(requestCode, resultCode, data);<br/>    }<br/>

</aside>


