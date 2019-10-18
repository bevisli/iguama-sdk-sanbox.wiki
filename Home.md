<div class="doc-article">
    <article class="doc-article-inner">
      <div class="typo">
        <div class="typo-content">
          <div class="lake-content-editor-core lake-engine" data-lake-element="root"><h3 id="8ee1ab4b" style="padding: 7px 0px; margin: 0px; font-weight: 700; font-size: 20px; line-height: 28px;">Import code</h3><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;"><strong>Step 1</strong>: Start the IDE such as Xcode, copy the files in the file into the folder and import them into the project.</p><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">
<strong>Step 2</strong>: Add import to where IGWebSiteSDK is required</p><div data-card-type="block" data-lake-card="codeblock" id="yXgHJ"><div class="lake-codeblock-content" style="border: 1px solid rgb(232, 232, 232); max-width: 750px; color: rgb(38, 38, 38); margin: 0px; padding: 0px; background: rgb(249, 249, 249);"><div class="" style="color: rgb(89, 89, 89); margin: 0px; padding: 16px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">
<pre class="cm-s-default" style="color: rgb(89, 89, 89); margin: 0px; padding: 0px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">#import &lt;IGWebSiteSDK&gt;</pre></div></div></div><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;"><br></p><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">

<h3 id="Userauthorization" style="padding: 7px 0px; margin: 0px; font-weight: 700; font-size: 20px; line-height: 28px;">User authorization</h3>
<p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">Open "AppDelegate.swif" file, and edit the following three parameters:<br></p>

<div data-card-type="block" data-lake-card="codeblock" id="H6rXs"><div class="lake-codeblock-content" style="border: 1px solid rgb(232, 232, 232); max-width: 750px; color: rgb(38, 38, 38); margin: 0px; padding: 0px; background: rgb(249, 249, 249);"><div class="" style="color: rgb(89, 89, 89); margin: 0px; padding: 16px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);"><pre class="cm-s-default" style="color: rgb(89, 89, 89); margin: 0px; padding: 0px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">
IGInteractionMethod.login(member_id: member_id, first_name: first_name, last_name: last_name, email: email, balance: balance, access_token: access_token) {     
  }
</pre></div></div></div>

<div data-card-type="block" data-lake-card="table" id="FeVyj" class=""><table class="lake-table" style="width: 681px; text-align: left; outline: none; border-collapse: collapse;"><thead><tr style="height: 33px;">
<td style="max-width: 150px; font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;"><strong>Parameters</strong></td>
<td style="max-width: 150px; font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;"><strong>Type/Required</strong></td>
<td style="min-width: 200px; font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;"><strong>Descreption</strong></td></tr></thead>
<tbody>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">member_id</td>
<td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style=" font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">User’s member id.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">first_name</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style=" font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">User’s first name.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">last_name</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/optional</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">User’s last name.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">email</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/optional</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">User’s email.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">balance</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">int/required</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">User’s available balance.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">access_token</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">Access token need to be verified when redeem.</td></tr>

</tbody></table></div>

<h3 id="Configuration" style="padding: 7px 0px; margin: 0px; font-weight: 700; font-size: 20px; line-height: 28px;">Configuration</h3>
<p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">Open "AppDelegate.swif" file, and edit the following three parameters:<br></p>

<div data-card-type="block" data-lake-card="codeblock" id="H6rXs"><div class="lake-codeblock-content" style="border: 1px solid rgb(232, 232, 232); max-width: 750px; color: rgb(38, 38, 38); margin: 0px; padding: 0px; background: rgb(249, 249, 249);"><div class="" style="color: rgb(89, 89, 89); margin: 0px; padding: 16px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);"><pre class="cm-s-default" style="color: rgb(89, 89, 89); margin: 0px; padding: 0px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {        
        // clientId、clientKey、exchageRate、themeColor、sdkLogoImage、isSandbox
IGInteractionMethod.config(clientId: “IOS_LATAMPASS_ID”, clientKey: “IOS_LATAMPASS_KEY”, exchageRate: 105, themeColor: “#1B0088”, sdkLogoImage: sdkLogoImge, isSandbox: false)
        return true
}
</pre></div></div></div>

<div data-card-type="block" data-lake-card="table" id="FeVyj" class=""><table class="lake-table" style="width: 681px; text-align: left; outline: none; border-collapse: collapse;"><thead><tr style="height: 33px;">
<td style="max-width: 150px; font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;"><strong>Parameters</strong></td>
<td style="max-width: 150px; font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;"><strong>Type/Required</strong></td>
<td style="min-width: 200px; font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;"><strong>Descreption</strong></td></tr></thead>
<tbody>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">clientId</td>
<td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style=" font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">Loyal program’s identity Id for SDK.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">clientKey </td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style=" font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">Alipay account login as a mobile number or email.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">themeColor</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">The theme color that displays in SDK</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">sdkLogoImage</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">file/required</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">The private key for the merchant. RSA in pkcs8 format.</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">isSandbox</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">True is for sandbox test, false is for prod evn.</td></tr>

</tbody></table></div>

</div>
        </div>
      </div>
    </article>
  </div>