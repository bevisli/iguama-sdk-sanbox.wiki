<div class="doc-article">
    <article class="doc-article-inner">
      <div class="typo">
        <div class="typo-content">
          <div class="lake-content-editor-core lake-engine" data-lake-element="root"><h3 id="8ee1ab4b" style="padding: 7px 0px; margin: 0px; font-weight: 700; font-size: 20px; line-height: 28px;">Import code</h3><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;"><strong>Step 1</strong>: import iguama_sdk.aar into libs folder in the merchant project, as shown in the figure below.
</br>Go to the project's Java Build Path and import iguama_sdk.aar under libs.
</br>Select Order and Export, and check iguama_sdk.aar. </p>

<p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">
<strong>Step 2</strong>: the build.gradle of your main project, add the following content to make the libs directory a dependent repository:</p><div data-card-type="block" data-lake-card="codeblock" id="yXgHJ"><div class="lake-codeblock-content" style="border: 1px solid rgb(232, 232, 232); max-width: 750px; color: rgb(38, 38, 38); margin: 0px; padding: 0px; background: rgb(249, 249, 249);"><div class="" style="color: rgb(89, 89, 89); margin: 0px; padding: 16px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">
<pre class="cm-s-default" style="color: rgb(89, 89, 89); margin: 0px; padding: 0px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">allprojects {     
               repositories {                
                   flatDir {             
                       dirs 'libs'         
                   }          
                } 
           }
</pre></div></div></div><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;"><br></p><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">

<p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">
<strong>Step 3</strong>: In the build.gradle of your App Module, add the following to the iguama_sdk SDK as a project dependency:</p><div data-card-type="block" data-lake-card="codeblock" id="yXgHJ"><div class="lake-codeblock-content" style="border: 1px solid rgb(232, 232, 232); max-width: 750px; color: rgb(38, 38, 38); margin: 0px; padding: 0px; background: rgb(249, 249, 249);"><div class="" style="color: rgb(89, 89, 89); margin: 0px; padding: 16px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">
<pre class="cm-s-default" style="color: rgb(89, 89, 89); margin: 0px; padding: 0px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">dependencies {    
                compile (name: 'iguama_sdk', ext: 'aar') 
}

</pre></div></div></div><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;"><br></p><p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">

<h3 id="Configuration" style="padding: 7px 0px; margin: 0px; font-weight: 700; font-size: 20px; line-height: 28px;">Configuration</h3>
<p style="font-size: 14px; color: rgb(38, 38, 38); line-height: 24px; letter-spacing: 0.05em; outline-style: none; overflow-wrap: break-word; margin: 0px;">Add the following declaration into file AndroidManifest.xml in the project:<br></p>

<div data-card-type="block" data-lake-card="codeblock" id="H6rXs"><div class="lake-codeblock-content" style="border: 1px solid rgb(232, 232, 232); max-width: 750px; color: rgb(38, 38, 38); margin: 0px; padding: 0px; background: rgb(249, 249, 249);"><div class="" style="color: rgb(89, 89, 89); margin: 0px; padding: 16px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">
<img src= 'https://lh3.googleusercontent.com/SQ9Fd-dnHW0Q9rYvY9Oni4DknOFn7vLT4ocu9654VoDap7Asf1rzW_8pIc8a9QZQGIua7bmWw8BBMrbjM_cw=w1920-h942-rw'/>
<pre class="cm-s-default" style="color: rgb(89, 89, 89); margin: 0px; padding: 0px; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0);">
<meta-data
            android:name="com.iguama.client_id"
            android:value="${client_id}" />
        <meta-data
            android:name="com.iguama.secret_key"
            android:value="${secret_key}" />
        <meta-data
            android:name="com.iguama.is_qa"
            android:value="true" />
        <meta-data
            android:name="com.iguama.icon"
            android:resource="@mipmap/ic_logo" />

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
<td style=" font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">Loyal program's secret key for SDK.</td></tr>


<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">ic_logo</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">file/required</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">logo display in sdk</td></tr>

<tr style="height: 33px;"><td style="color: rgb(0, 0, 0); font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">isSandbox</td>
<td style="color: rgb(0, 0, 0);  font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">string/required</td>
<td style="font-size: 14px; white-space: normal; overflow-wrap: break-word; border: 1px solid rgb(217, 217, 217); padding: 4px 8px; cursor: default;">True is for sandbox test, false is for prod evn.</td></tr>

</tbody></table></div>

</div>
        </div>
      </div>
    </article>
  </div>