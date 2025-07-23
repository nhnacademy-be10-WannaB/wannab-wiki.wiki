### 0. 우테코 포매터 파일
```xml
This XML file does not appear to have any style information associated with it. The document tree is shown below.
<code_scheme name="WootecoStyle">
<script/>
<option name="OTHER_INDENT_OPTIONS">
<value>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
<option name="USE_TAB_CHARACTER" value="false"/>
<option name="SMART_TABS" value="false"/>
<option name="LABEL_INDENT_SIZE" value="0"/>
<option name="LABEL_INDENT_ABSOLUTE" value="false"/>
<option name="USE_RELATIVE_INDENTS" value="false"/>
</value>
</option>
<option name="INSERT_INNER_CLASS_IMPORTS" value="true"/>
<option name="CLASS_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="NAMES_COUNT_TO_USE_IMPORT_ON_DEMAND" value="999"/>
<option name="PACKAGES_TO_USE_IMPORT_ON_DEMAND">
<value/>
</option>
<option name="IMPORT_LAYOUT_TABLE">
<value>
<package name="" withSubpackages="true" static="true"/>
<emptyLine/>
<package name="" withSubpackages="true" static="false"/>
</value>
</option>
<option name="RIGHT_MARGIN" value="120"/>
<!--  <option name="RIGHT_MARGIN" value="100" />  -->
<option name="JD_ALIGN_PARAM_COMMENTS" value="false"/>
<option name="JD_ALIGN_EXCEPTION_COMMENTS" value="false"/>
<option name="JD_P_AT_EMPTY_LINES" value="false"/>
<option name="JD_KEEP_EMPTY_PARAMETER" value="false"/>
<option name="JD_KEEP_EMPTY_EXCEPTION" value="false"/>
<option name="JD_KEEP_EMPTY_RETURN" value="false"/>
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_BEFORE_RBRACE" value="0"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<option name="BLANK_LINES_AFTER_CLASS_HEADER" value="0"/>
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="SPACE_BEFORE_ARRAY_INITIALIZER_LBRACE" value="true"/>
<codeStyleSettings language="JAVA">
<option name="KEEP_CONTROL_STATEMENT_IN_ONE_LINE" value="false"/>
<option name="KEEP_BLANK_LINES_IN_CODE" value="1"/>
<!--  <option name="BLANK_LINES_AFTER_CLASS_HEADER" value="1" />  -->
<!--  <option name="ALIGN_MULTILINE_PARAMETERS" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_RESOURCES" value="false" />  -->
<!--  <option name="ALIGN_MULTILINE_FOR" value="false" />  -->
<option name="CALL_PARAMETERS_WRAP" value="1"/>
<option name="METHOD_PARAMETERS_WRAP" value="1"/>
<option name="EXTENDS_LIST_WRAP" value="1"/>
<option name="THROWS_KEYWORD_WRAP" value="1"/>
<option name="METHOD_CALL_CHAIN_WRAP" value="1"/>
<option name="BINARY_OPERATION_WRAP" value="1"/>
<option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true"/>
<option name="TERNARY_OPERATION_WRAP" value="1"/>
<option name="TERNARY_OPERATION_SIGNS_ON_NEXT_LINE" value="true"/>
<option name="FOR_STATEMENT_WRAP" value="1"/>
<option name="ARRAY_INITIALIZER_WRAP" value="1"/>
<option name="WRAP_COMMENTS" value="true"/>
<option name="IF_BRACE_FORCE" value="3"/>
<option name="DOWHILE_BRACE_FORCE" value="3"/>
<option name="WHILE_BRACE_FORCE" value="3"/>
<option name="FOR_BRACE_FORCE" value="3"/>
<option name="PARENT_SETTINGS_INSTALLED" value="true"/>
<indentOptions>
<option name="INDENT_SIZE" value="4"/>
<option name="CONTINUATION_INDENT_SIZE" value="8"/>
<option name="TAB_SIZE" value="4"/>
<!--  <option name="INDENT_SIZE" value="2" />  -->
<!--  <option name="CONTINUATION_INDENT_SIZE" value="4" />  -->
<!--  <option name="TAB_SIZE" value="2" />  -->
</indentOptions>
</codeStyleSettings>
</code_scheme>
```

### 1. IntelliJ 좌측 상단의 Settings 메뉴 선택
<img width="362" height="397" alt="image" src="https://github.com/user-attachments/assets/ac2fda09-21e3-4b9d-a768-0819df0a1da8" />
### 2. Editer - Code Style - Java 순서로 선택하기

### 3. Scheme 옆에 … 세개 있는거 누르기
<img width="899" height="524" alt="image" src="https://github.com/user-attachments/assets/f89eff3f-49a4-4d80-91fc-fbffce5a39e8" />
### 4. 그 후 IntelliJ IDEA code style XML 선택하기

위에 올린 파일 넣기

적용하면 끝

## 추가 : 코드를 저장할때마다 포매터 작동시키려면?

`Tools` - `Actions on Save` 에서 `Reformat code`, `Optimize imports` 를 체크해주면 끝

<img width="909" height="644" alt="image" src="https://github.com/user-attachments/assets/8193a004-2222-49fa-9244-807c4aceb5e3" />
