# Adrepo Notes

## Current Task

Task TOTO

- đọc thông tin vận hành trong wiki (daily checking)
- turn off nginx server and restart (when deploy gặp sự cố)
- batch alert chạy lúc mấy giờ, phạm vi check bao nhiêu ngày?

## Project Specification, Thiết kế

- Có các actors: end user, adrepo, platform (tiktok, twitter), etl, web api của everrise.
- Có 2 bên: Adrepo và ETL. ETL chính là bên cty của mình. ETL bao gồm web API & Batch.

- End user
  - chạy quảng cáo
  - Vào front end của ad repo đăng ký để được nhận report quảng cáo
  - adrepo re-direct tới web api của everrise

End user có tài khoản quảng cáo trên các platform (twitter, facebook). Everries làm việc với adrepo, báo cáo cho ads report cho phía adrepo, không làm trược tiếp với khách hàng end user. Adrepo là khách hàng của everrise.

web api (elt harbest) nhận re-direct từ adrepo, cho advertiser authenticate trên platform. Sau đó api lấy token của khách hàng lưu vào database. Phía adrepo không lưu token ủy quyền của khách hàng.

We only lấy thành tích quảng cáo (the only thing we care about). Everries không chạy quảng cáo.

Phía everrise không làm front end, đã bán front-end cho phía ad repo. Everrise trả dữ liệu report cho adrepo, adrepo trả cho end user.

end user only work with adrepo (sale), end user không biết sự tồn tại của everrise

batch nằm trên ec2, rds (relational database) cũng là service trên aws

- ELT harbest -> `play` framwork (for handling the HTTP request stuff), java, only use scala build tool
- ETL batch -> no framework, java thuần

- batch create queue tạo, tạo rồi batch export
- batch getReport data, getMaster data

- table names: `queue`, `dsp_advertiser`
- Cả 2 phía etl & adrepo đều có table `queue` cái tên giống nhau.

ETL chỉ cung cấp data as is returned from API. ETL không biến đổi dữ liệu. Khách hàng muốn biến đổi thì tự họ làm, ETL không làm.  
rule dự án: api trả về cái gì thì trả cho khách hàng cái đó, không xào nấu thêm phức tạp

- master data là field liên quan tới business, report, khách hàng quan tâm
- metadata là field technical nerd, khách hàng không quan tâm

- `dspType` là tên của các platform (twitter, facebook)
- `advertiser id`
- `oauth id`

- Có 3 loại batch chính trong project:
  1. get advertiser list (get ad account, get advertiser master): đối tượng là `oauth id`, cho từng platform
  2. get master data: đối tượng là advertiser id
  3. get report data: đối tượng là advertiser id

- Có 2 level:
  1. Oauth id (tài khoản quản lý, tài khoản cha, `m_input_platform_auth`): dùng đăng nhập vào platform, có token chứng thực của platform đó, oauth id không chạy quảng cáo; chỉ oauth id mới có token, advertiser id không có token, dùng token của oauth id
  2. advertiser id (`ad account`): 1 queue lấy cho 1 advertiser id, là đối tượng chạy quảng cáo

1 user (user của adrepo) có thể tạo nhiều oauth id (tài khoản cha) để chạy quảng cáo trên nhiều platform

- Có hai loại báo cáo: `master data` & `report data`
- Mỗi một format báo cáo là một loại `report_type`

- `report data`: kết quả quản cáo, score, thành tích, metric quảng cáo (view, click)
- `master data`: metadata, khách hàng không quan tâm, id quản cáo, type quản cáo
  - master ko chứa metric, report data chứa metric và id để join tới master

redshift là data warehouse

queue = yêu cầu tạo report data & master data cho quảng cáo

- 1 agency (tài khoản đăng nhập) -> nhiều `parent account`.
- 1 parent account -> only 1 platform & token correspond to that platform

- Mỗi một tài khoảng quảng cáo cha (`parent_account`) có 1 oauth id & token riêng của nó
- parent account (tài khoản quản lý cha) = `m_input_platform_oauth` = `dsp_account`
- oauth id = tài khoản parent
- Tài khoản cha không tạo quảng cáo

- Mỗi parent account có thể tạo nhiều tk quản lý con = `advertiser` = `ad account`. Đây chính là đối tượng có thành tích quảng cáo, chạy quảng cáo.

- Don't confuse
  - `Account ID`: Adrepo User ID
  - `ad account ID`
- They are different!

- server id: `2` cái server chạy cái batch

Mình đang lấy dữ liệu report theo Asynchronous (tiktok, twitter)

---

app id: id của phía ETL adrepo (bên mình) khi làm việc với platform để xin token

`etl_harbest.m_agency` của harbest chứa gì => agency = account khách hàng của adrepo

Một `Ad ID` có thể chứa một `Creative ID`, nhưng một `Creative ID` (video gốc) có thể được dùng lại trong nhiều chiến dịch khác nhau.

creative (N.): video, hình ảnh của một quảng cáo

- một ad có nhiều video or images, mỗi video/hình ảnh có một `creative id` định danh. Nhưng sẽ có chung một `ad id`
- creative name là tên của tấm hình/ video

---

Giờ Nhật Bản (`JST` - Japan Standard Time) nhanh hơn giờ Việt Nam (`ICT` - Indochina Time) đúng 2 tiếng. Khi ở Việt Nam là 10:00 sáng, thì tại Nhật Bản đã là 12:00 trưa.

## Project Rules

Dù hiện tại nhiều IDE vẫn hiểu (vẫn render được) khi sử dụng tag `<code>` nhưng theo a mới tìm hiểu thì từ giờ chúng ta sẽ chuyển sang format chuẩn sau đây.

Khi trong Javadoc có các ký tự : `<, >, &` thì nên bọc bằng `{@code ...}`  
Ví dụ: `@return {@code List<Object>}`

Ở một số thư viện/ngôn ngữ lớn còn 1 style khác là escape HTML  
ví dụ: `@return <code>List&lt;Object&gt;</code>`

nhưng kiểu này a thấy khó nhớ => không xài

---

unit test

- dùng assert equal, không dùng is() and assert That
- dùng assert equal, không dùng assert true, assert false

method phải có javadoc

---

Sợ 2 bạn quên nên nhắc lại 1 lần cho chắc nha  
Với source code của công ty  
Không push lên Respository cá nhân (Github, Bitbucket,....)  
Nếu được phép push thì phải setting Private, không được để public  
Tất cả thông tin về dự án (đặc biệt là thông tin tài khỏan, thông tin chứng thực,....) không được sử dụng cho mục đích cá nhân  
Nếu có tạo Repository cho mục đích học tập cá nhân thì không sử dụng tên công ty, tên dự án của công ty, dù là đặc tên cho dự án, cho thư mục, tên file gì đó

### Tạo Task & Báo cáo tiến độ

Task english David tạo: <https://ever-rise.backlog.jp/view/ER100FUJIYAMA-7939>

- background
- Problem
- Impact

- làm không được thì báo cáo là không làm được => không báo cáo láo
- task thiếu thông tin, task làm ko được thì kiểm chứng => không làm
- chứng minh task này fraud, không cắm đầu làm task bị fraud
- đọc task ko hiểu thì confirm lại clear task rồi mới làm

- Title:
  - batch or webAPI?
  - Platform?
  - Report data or master data?
  - mục đích củ task (short, concise)

Goal

- Type:
  - feature: add new feature mới
  - refactor: chỉnh sửa code cũ nhưng không thay đổi output của code
  - task

- Không để trống description
  - current problem
  - expected solution

`end date` cập nhật theo tiến độ thực hiện nhưng mỗi lần edit date thì phải báo người quản lý, tránh bị động.

viết báo cáo & báo cáo tiến độ => very important

add child issues để chia nhỏ một task/batch lớn, một child ticket làm một chức năng => smaller pull requests are better than a big big PR

- output task:
  - task điều tra: use bullets (gạch đầu dòng)
  - task code: pull request + screenshots, log file,

- Tạo ticket con thì dẫn link đến ticket cha và tên theo format `{id cha} {title cha} / {titple con}`
- Chỉ dẫn link ticket parent, không quan tâm cấp cao hơn (grand parent)

- Các mốc thời gian báo cáo hằng ngày
  - 08h30 sáng (sau khi họp sáng công ty, trước buổi họp vào lúc 09h00): công việc dự định thực hiện trong ngày, tiến độ hiện tại.
  - 15h00 chiều (trước buổi họp vào lúc 15h30): tiến độ hiện tại.
  - 17h00 chiều: tiến độ hiện tại.

---

naming task use only direct-parent

grand children task tạo độc lập, không bỏ chung nhiều quá

---

Báo cáo buổi chiều là

Tổng hợp toàn bộ công việc thực hiện trong ngày, cập nhật tiến độ, task

Hiện tại cả hai đều chỉ đang báo cáo công việc hiện đang thực hiện (những task có làm lúc sáng nhưng đã xong không thấy báo cáo)

Nếu a bê nguyên báo cáo này cho sếp đọc, sếp sẽ nghĩ 2 bạn cả ngày chỉ làm 1 task

Còn nếu hai bạn nghĩ a phải có trách nhiệm lướt lại từng comment để tự thống kê danh sách task hai bạn đã làm từ sáng giờ thì không có chuyện này đâu nhé

====

Cái này đã nhắc rồi chứ không phải chưa

## Build & Setup the Project

### Setup Batch

- Location jdk java 8 local: `C:\Users\anhao\.jdks\corretto-1.8.0_492`
- Database dùng MySQL

khi chạy script sql để tạo database & insert data trong `DBeaver` thì phải right-click -> `execute script`

When you highlight multiple queries in DBeaver and hit Ctrl + Enter (which is "Execute SQL Statement"), DBeaver behaves in a very specific way: It ignores the highlighted boundaries and tries to merge both of your separate `INSERT` statements into one single, massive query before sending it to MySQL. MySQL then sees two `INSERT INTO` headers in a single query and throws the syntax error `1064`.  
To run both highlighted statements together successfully, you must use DBeaver's Script Execution system instead of the "Statement" execution.

---

đăng nhập vào S3 lấy key trong file `config.property`

Thêm vào `pom.xml`

```xml
<plugin>
  <artifactId>maven-war-plugin</artifactId>
  <version>3.2.0</version>
  <configuration>
    <warSourceExcludes>WEB-INF/classes/**/.,WEB-INF/lib/*.jar</warSourceExcludes>
    <attachClasses>true</attachClasses>
    <classesClassifier>classes</classesClassifier>
  </configuration>
</plugin>

<dependency>
    <groupId>commons-codec</groupId>
    <artifactId>commons-codec</artifactId>
    <version>1.15</version>
</dependency>
```

Thêm vào `pom_batch.xml`

```xml
<dependency>
  <groupId>jp.co.everrise</groupId>
  <artifactId>ag</artifactId>
  <version>3.01.03</version>
  <classifier>classes</classifier>  <!-- Thêm dòng này -->
  <type>jar</type>                   <!-- Đổi từ war sang jar -->
</dependency>
```

hoặc phải bấm nút sync project trong tool intelliJ

Spec & Versions:

AesUtilsTest có chứa key decrypt

### Setup Web API

```bash
sbt run
# or
sbt -jvm-debug 9999 run

# http://localhost:9000/swagger
```

- window command promt, power shell will run the `sbt.bat` before the `sbt` in your path environment. It checks your current directory (.) first before looking anywhere else.
- Muốn force chạy `sbt` trong path, không chạy `sbt.bat` thì phải làm vài chiêu trò => poor design

- git bash, unix environment will run `sbt` inside your path. The current directory is completely ignored by default when resolving commands. This is a fundamental security feature designed to prevent malicious scripts from hijacking standard commands (like creating a fake `ls` script in a folder).
- Use `./sbt` to force use the local

---

Các chỉnh sửa trong `application.conf`

```text
## JDBC Datasource
db {
  # You can declare as many datasources as you want.
  # By convention, the default datasource is named `default`
  default {
    driver = com.mysql.jdbc.Driver
    url = "jdbc:mysql://localhost:3306/etl_harbest?useUnicode=true&characterEncoding=utf-8&autoReconnect=true&useSSL=false"
    # url = "jdbc:mysql://adrepo-etl-dev.cmc5p7xnpwhi.ap-northeast-1.rds.amazonaws.com/etl_harbest?useUnicode=true&characterEncoding=utf-8&autoReconnect=true&useSSL=false"
    # (staging) url = "jdbc:mysql://adrepo-etl-staging.cmc5p7xnpwhi.ap-northeast-1.rds.amazonaws.com/etl_harbest?useUnicode=true&characterEncoding=utf-8&autoReconnect=true&useSSL=false"
    # (production) url = "jdbc:mysql://adrepo-etl.cmc5p7xnpwhi.ap-northeast-1.rds.amazonaws.com/etl_harbest?useUnicode=true&characterEncoding=utf-8&autoReconnect=true&useSSL=false"
    username = "root"
    password = "root"
    # username = "adrepo"
    # password = "password"
    # (production) password = "4y5NKV79QUz3D1UnLN"
    logSql = true
    autocommit = true
  }
}

```

---

3 tables sau phải có dữ liệu: `m_api_token`, `m_login_user`, `m_contract_company`

Khi query nó get api token => lấy login user id => lấy contract conpany id

#### Setup Unit Test for Web API

Read this wiki <https://ever-rise.backlog.jp/alias/wiki/557867>

Bật docker image `dynamodb-local` lên. Hoặc chỉ cần bật docker lên cho engine nó chạy.

tải IntelliJ plugin `Ebean enhancer` => Build > toggle Ebean enhancement

vào setting > `Build, Execution` > Enable annotation processing

run `sbt clean compile`

```txt
# add to `conf/AwsCredentials.properties`
accessKey=hoge
secretKey=fuga

# Edit conf/test.application.conf
# vào tạo database named `hb_test` để tránh bị mất dữ liệu
# The file `application.conf` bình thường sẽ không được sử dụng.
db {
  # You can declare as many datasources as you want.
  # By convention, the default datasource is named `default`
  default {
    driver = com.mysql.jdbc.Driver
    url = "jdbc:mysql://127.0.0.1/hb_test?useUnicode=true&characterEncoding=utf-8&autoReconnect=true&useSSL=false"
    # url = ${?MYSQL_CONNECTION_URL}
    username = "root"
    password = "root"
    schema = "hb_test"
    logSql = true
    autocommit = true
  }
}
```

đôi khi call endpoint có thể bị lỗi 401 Unauthorized vì sai database trong file config. Sửa mà quên.

### AWS Deployment & Test

<https://adrepo-etl.client.harbest.jp/swagger>

config web api: <https://ever-rise.backlog.jp/alias/wiki/625119>

---

- Batch process EC2 có 2 linux user:
- `ec2-user`: home dir có file `.ETL-DEV-PROCESS`
- `adrepo-batch`: home directory không có gì nhiều; đây là user chạy crontab

- `/opt/ag/ag_batch/` chứa các thứ sau: file `.jar` chạy batch, `config.properties`, các files lock, các file configs khác như email.
  - File log của batch nằm trong `/opt/ag/logs/`
- build file jar copy lên `~` của `ec2-user`. Rồi từ đó chạy `/home/ec2-user/deploy_batch.sh` copy file jar qua bên `/opt/ag/ag_batch/`.
- Copy `config.properties` lên `/opt/ag/ag_batch/` & cấp quyền cho `adrepo-batch` và `ubuntu` (user chạy batch `java` trên selenium).

---

build file ở local, có thể vào file `.jar`, `.zip` coi nội dung file `.class` luôn cho chắc.

web api, sau khi run sh deploy > check màn hình swagger > check process id, start time (`ps aux`)

---

Lệnh EC2

```bash
# current crontab is set for `adrepo-batch` user 
#    => we must switch to adrepo-batch user before backing up it
$ sudo su adrepo-batch
$ crontab -l > /opt/ag/ag_batch/backup_cron/crontab_{YYYYMMDD}.backup
# remove crontab
crontab -r
# -l — Flag stands for list.
crontab -l

sh ./deploy.sh
date
java -version
nginx -v
cat /etc/nginx/conf.d/client_www.conf
less deploy.sh
vim deploy.sh
ps aux | grep java

mv etl-harbest-webapi.zip_20260810132227 ..
mv etl-harbest-webapi.zip_20260810132227 etl-harbest-webapi.zip

sudo kill -9 pID
#pID: the second value (after user name) in the process information line
```

---

`etl-harbest-webapi.zip` sau khi unzip ra & deploy sẽ giống như thế này. File `webapi.log` là file log trong ngày. Mỗi ngày sẽ có batch tự động upload file log này lên `s3://adrepo-etl/etl-harbest-webapi/logs/`.

```bash
[ec2-user@ip-192-168-0-224 etl-harbest-webapi]$ pwd
/opt/etl-harbest-webapi
[ec2-user@ip-192-168-0-224 etl-harbest-webapi]$ ls -la
total 192
drwxr-xr-x. 5 ec2-user ec2-user   111 Sep 16 15:47 .
drwxr-xr-x. 7 root     root       111 Sep 16 15:47 ..
-rwxr-xr-x. 1 ec2-user ec2-user 12154 Jul 20 14:46 README.md
-rw-r--r--. 1 ec2-user ec2-user     7 Sep 16 15:47 RUNNING_PID
drwxr-xr-x. 2 ec2-user ec2-user    62 Sep 16 15:47 bin
drwxr-xr-x. 5 ec2-user ec2-user 16384 Sep 16 15:47 conf
drwxr-xr-x. 2 ec2-user ec2-user 16384 Sep 16 15:47 lib
-rw-------. 1 ec2-user ec2-user 68470 Sep 16 16:23 nohup.out
-rw-r--r--. 1 ec2-user ec2-user 76128 Sep 16 16:23 webapi.log
```

### Test account

k

### Compare data

Recursively extract and Keep the Original `.csv.gz` Files in cwd

`find . -name "*.csv.gz" -exec gunzip -k {} +`

- account id, advertiser id
- 4, 1769
- 117, 26972
- 1015, 26381

## Directory Path Locations

### Batch paths

```bash
BATCH_ROOT = /opt/ag/ag_batch/

/** The log path of checkProcessState*/
PROCESS_STATE_LOG_DIR = /opt/ag/ag_batch/process_watcher

# log path (batch log)
LOG_DIR = /opt/ag/logs/

# crontab backup
/opt/ag/ag_batch/backup_cron/crontab_{YYYYMMDD}.backup

# TEMP_UPLOADED_CSV_PATH
/opt/ag/ag_batch/file_upload/csv_upload/ + master/{account_id}/{dsp_type}/{masterS3Key}/{getMasterQueue_id}_{advertiser_id}.csv.gz
```

- batch_root (`/opt/ag/ag_batch/`) contain:
  - Config files: `config.properties`, `alert_import_daily_unique_advertiser_list_mail_to.txt`
  - `.lock` files (lock files) của các batch
  - Khi chạy script `deploy.sh` sẽ copy file `.jar` vào đây

### ETL Harbest Web api paths

Để ứng dụng hoạt động thì cần lưu file `application.conf` theo đường dẫn: `\opt\web-api-conf\application.conf`

Trước khi unzip thì script deploy sẽ kill process web api đang chạy

```bash
#---Uncomment this block before deployment if a process is already running. Check using: ps aux | grep java---
runningPID=$(</opt/etl-harbest-webapi/RUNNING_PID)
if [ -z "$runningPID" ]; then
      echo "\$runningPID is not found. Please check again"
      exit 1
fi

sudo kill -9 ${runningPID}
#---Uncomment this block before deployment if a process is already running----
```

Sau đó nó sẽ unzip và move file

```bash
unzip /home/ec2-user/etl-harbest-webapi.zip
sudo mv /home/ec2-user/etl-harbest-webapi /opt/
cd /opt/etl-harbest-webapi/
nohup ./bin/etl-harbest-webapi &
```

---

Before deploying, back up webapi.log (`/opt/etl-harbest-webapi/webapi.log`) to S3 (`s3://adrepo-etl/etl-harbest-webapi/logs/`)

According to `logback.xml` and `application.conf`, the full log is written to: `webapi.log` (directly in your project root folder: `c:\Users\anhao\Desktop\document\etl-harbest-practice\webapi.log`)

### linux ec2 path

copy build file from local to home directory on ec2 instance

- Nơi chứa file jar backup sau khi chạy script deploy:
  - batch: `~/ag_backup/`
  - web api: `~/backup/etl-harbest-webapi.zip_${BUILD_DATE}`

### s3 paths

master data path: `{bucket_name}/master/{account_id}/{dsp_type}/{masterS3Key}/{getMasterQueue_id}_{advertiser_id}.csv.gz`

The part after `{bucket_name}/` is the `s3 key`

account id & advertiser id đều lấy từ queue

report data path: `{bucket_name}/report_data/{account_id}/{report_type}/{getReportQueue_id}_{advertiser_id}_{rangeFrom}_{rangeTo}.csv.gz`

`account_id` = ADREPO_USER_ID

- `bucket_name` can be:
  - `AMAZON_BUCKET_NAME=adrepo | adrepo-development` (`s3://adrepo`) or
  - `ETL_AMAZON_BUCKET_NAME=adrepo-etl` (in `config.properties`)

---

the S3 key is not just the folder path — it is the complete path including the file name and its extension

How S3 Keys Work

Flat Storage Architecture: In Amazon S3, there is no real hierarchical folder structure like on a local hard drive. Instead, S3 is a flat key-value store where the key is the entire unique identifier for an object inside a bucket. The slashes (`/`) are just delimiters used to simulate a directory structure in the AWS console

## ETL Batch

### Batch Basics

This is a maven project.

- If using profile. Please check resources in `src/main/resources/conf/${profile.resource.folder}`. Verify the following files:
  - `config.properties`
  - `config.dicon`: file cấu hình của Seasar2 Framework, dependency injection config => không quan tâm `ag` nên không quan tâm file này luôn
  - `log4j.properties`: thư viện `Log4j`, quyết định cách mà `LOG_INFO` và LOG_ERROR (mà bạn đã hỏi) sẽ hoạt động.

- Khi lấy data có 3 thông tin cần quan tâm:
  1. đối tượng: oauth id, advertiser id
  2. data type (master data or report data or ad list)
  3. token chứng thực

lấy report data trả về csv, không phải json => nên không thể dùng jackson để mapping report data sang dto được mà phải làm cách cực nhọc hơn

tìm queue trong table -> xử lý queue, status 2 sucess, show log, upload lên s3

adrepo call web api của everrise, everrise lấy token ủy quyền. Adrepo không lưu token của khách hàng.

- S3 của adrepo được dùng để communicate với ETL (queue, data trả về)
- S3 của etl only used for back up, logs

- adrepo tạo queue -> batch export (của adrepo) đổ lên S3
- ETL lên S3 kiểm tra, batch import (của adrepo) vào table queue (của adrepo)
- cả 2 bên adrepo & everrise đều có batch import và export của riêng mình

Hay nói miệng là "import danh sách queue".

2 batch get data (report & master) chạy xong -> đẩy data lên S3 của adrepo, update table `queue` của mình. Sau đó batch export của mình update queue table lên S3 cho adrepo cập nhật. Mục đích là keep the two queue tables của hai bên đồng nhất với nhau.

`m_input_platform` => m là master

---

Decrypt & encrypt access token nằm trong file `AesUtilsTest.testDecrypt()`. Lấy cái key nằm trong `config.properties` thay vô rồi chạy. Trong test không phải key thực tế.

### Constants, Catalogs

`ERROR_TYPE` của của queue lấy report data

- `0`, `NORMALLY_RESULT`, account is not found, không tìm thấy auth token trong table (lỗi do auth Id không tồn tại trong table etl_harbest.m_input_platform_auth)
- `1`, `ERROR_CANNOT_HANDLE`, error of ETL process, An error requiring further investigation on the ETL side; not call API and not use S3 yet
  - nói chính xác hơn là những lỗi liên quan tới logic xử lý nội bộ, setting thiếu...không liên quan đến việc call API
  - vậy nếu error type = 1 thì có thể kết luận 90% là chưa call api, lỗi nằm trước phần call api
- `2`, `ACCOUNT_INFO_ERROR`, authentication error, authentication fail (đã call API của platform)
- `3`, `DOWNLOAD_TIMEOUT`, cannot retry, This is usually a problem on the platform side and will resolve itself over time.
  - Retry 3-4 lần vẫn không thành công thì throw lỗi này
- `4`, `DOWNLOAD_UNKNOWN_ERROR`, unexpected error, An API error with an unknown cause. In principle, it will resolve itself over time. Đã call API (chứng thực thành công), lỗi, không cần retry vì chắc chắc vẫn sẽ fail
- `5`, `GENERATE_TSV_ERROR`, If an error occurs during the process of writing data acquired from the platform to a TSV file for S3 upload
- `INSERT_ERROR` (6) redshift
- `7`, Unable to retrieve data; retry not possible (normal result)

`catalog\GET_REPORT_ERROR_TYPE.java`

Throw object `GetReportException` có 2 input: report error type và string message

error type = `null` nghĩa là queue chưa được chạy, chứ nếu đã chạy thì không thể là `null` được

api trả về bad request (request sai format) thì không cần retry => sẽ không gặp lỗi timeout

[error detail type](https://docs.google.com/spreadsheets/d/11HpIRsqNgSZkRr6mDMRQ8scQSDx76pSoyKUa4kdzQZ4/edit?gid=440079028#gid=440079028)

[backlog wiki error detail type](https://ever-rise.backlog.jp/alias/wiki/567744)

---

Queue Status, Type

- Report Queue Status (`entity/etlAdrepo/AbstractGetReportQueue.java`):
  - 0, `NOT_PROCESS`
  - 1, `DOWNLOADING`
  - 2, `DOWNLOADED`
  - 3, `INSERT_SCHEDULED`
  - 4, `INSERTING`
  - 5, `INSERTED`
  - 8, `DOWNLOAD_ERROR`
  - 9, `INSERT_ERROR`
  - 10, `VALIDATION_ERROR`
- Report Queue type:
  - `CREATED_BY_MANUALLY`, (0)
  - `CREATED_BY_SCREEN`, (1)
  - `CREATED_FOR_YESTERDAY`, (2) lấy dữ liệu 1 ngày trước
  - `CREATED_FOR_40_DAYS_AGO`, (3) lấy dữ liệu 40 ngày trước
  - `CREATED_FOR_SYNC_ETL_AND_ADEBIS`, (4)
  - `CREATED_FOR_EXTERNAL_SYSTEM_TRANSFER`, (5)

Chỉ queu_type 4 mới có status 77

---

- Master Queue Status (`entity/etlAdrepo/GetMasterQueue.java`):
  - `NOT_PROCESS` (0)
  - `DOWNLOADING` (1)
  - `DOWNLOADED` (2)
  - `DOWNLOAD_ERROR` (7)
- Master Queue type (`entity/etlAdrepo/GetMasterQueue.java`)
  - `CREATED_BY_MANUALLY`, (0)
  - `CREATED_BY_BATCH`, (1)
  - `CREATED_BY_SCREEN`, (2)
  - `CREATED_FOR_SYNC_ETL_AND_ADEBIS`, (4)

---

Mỗi platform sẽ có `REPORT_TYPE` khác nhau, không giống nhau. Coi trong `/catalog/REPORT_TYPE.java`.

report_type will determine: data_level, metrics, dimensions, target date, data level

- File `catalog/DSP_TYPE.java`
- Column `m_input_platform_auth.input_platform_id` thì xem trong `catalog/M_INPUT_PLATFORM.java`.
- Platform nào có trong DSP_TYPE mà không có trong `M_INPUT_PLATFORM` thì tức là không còn support. Những platform trong `M_INPUT_PLATFORM` là còn đang support.

input_platform_id = m_input_platform

| Platform         | M_INPUT_PLATFORM | DSP_TYPE |
|------------------|------------------|----------|
| BYPASS           | 36               | 3        |
| FACEBOOK         | 2                | 10       |
| TWITTER_API      | 1                | 21       |
| CRITEO_REST      | 28               | 28       |
| NEND             | 37               | 18       |
| LINE             | 27               | 20       |
| OUTBRAIN         | 14               | 34       |
| IMOBILE          | 16               | 16       |
| GOOGLE_ANALYTICS | 3                | ??       |
| GOOGLE_ADWORDS   | 17               | ??       |
| DBM              | 18               | 11       |
| LOGICAD          | 19               | 19       |
| FREAK_OUT        | 8                | 8        |
| SCALE_OUT        | 9                | 9        |
|         TIKTOK         |         35         |     35     |
|            LineApi            |                    |      27      |
|                Adcent               |                    |       23       |
|                   AdMatrix                  |                    |        22        |

---

table const

- type 1 = bộ grouping constant
  - type 1 = 3 là process max thread
  - type 1 = 4 là wait time (sleep)
- type 2 = server id (or dsp type tùy thiết kế)
- type 3 = batch type
- type 4 = dsp type

Có 5 values `VALUE1` to `VALUE5`

### Batch GetMaster

`BatchGetMasterFreakOut`

upload lên S3 tại `adrepo-development/master/{agency id}/{etl input platform auth id}/{master type}/csg.gz`

### Batch DownloadReport

`BatchDownloadReportTwitterAPI`

??? Còn cái map không hiểu  
tạo job async get report rồi. Nhưng report json api trả về không có đủ dữ liệu (chỉ có id). Nên tạo thêm các maps để mapping dữ liệu.

upload lên S3 tại `adrepo-development/report_data/{agency id}/{report type id}/csg.gz`

Twitter report, format của ETL coi trong file `TwitterApiStandardReportDto.toCsvLineAsStringArray()`. Format này phải match với từ API trả về.

ConsumerKey & ConsumerSecret là đi với cái APP (trong `config.properties`)

Project mình chỉ dùng những entity sau: `LINE_ITEM`, `PROMOTED_TWEET`

The `placements` array can include the following values: `ALL_ON_TWITTER`, `SPOTLIGHT`, and `TREND`. It indicates which placements should be requested for the given entity ID.  
Placement determines whether metrics are pulled for ads that served on or off of X. Only a single placement value can be specified per request

Segmented campaign metrics are only available via the asynchronous analytics endpoints. Campaign metrics can be broken out by location, gender, interest, keyword, and more. For a full list of options, see the Metrics and Segmentation page. In order to request segmented metrics, use the `segmentation_type` request parameter when creating the job.

Segmentation Type đang support: `AGE`, `GENDER`, `METROS`, `PLATFORMS`

Method `GetReportTwitterAPIService.sendRequestCreateReportJobForStandardReport()` chứa cấu trúc url post tạo job async.

metric group `MEDIA` không còn support

End time is **exclusive**. For example, a request with start_time=2026-01-01T00:00:00Z and end_time=2026-01-02T00:00:00Z will return a single day’s worth of analytics metrics (not two) as this time range covers only a 24 hour period.

---

Tiktok

### Batch Export-Import Queue

Table `etl_adrepo.input_adrepo_last_exported_update_time` => dùng để biết queue nào đã được update để mà cập nhật cho phía adrepo (S3).

Batch export queue (status) cho phía adrepo có input là một `dsp_type`.

- Vào `input_adrepo_last_exported_update_time` tìm last update time của `dsp_type` đó (master 1 dòng, report 1 dòng). Ở đây gọi là $A_1, A_2$.
- Vào table `get_master_queue` và các tables `get_report_queue_{platform}` của platform tương ứng, lấy tất cả queue có updated time $\geq A_1, \geq A_2$

Column `queue_id` trong table `input_adrepo_last_exported_update_time` là id của queue có update time gần nhất trong table `get_master_queue` & `get_report_queue`. Mục đích của column này là để có thể sử dụng điều kiện $\geq$ ở bước trên nhưng không sợ lấy duplicate queue.

Sử dụng time trong `update_micro_time` có micro-second, time trong `updated_at` chỉ chính xác tới second sẽ sinh ra nhiều queue có thời gian giống nhau tới từng giây.

- import từ `adrepo-development/etl`
- `input_etl` phía adrepo xuất cho mình (ETL)
- `input_adrepo` phía mình (ETL) xuất cho adrepo
- Trong mỗi directory kể trên lại chia ra làm 3 sub-directories:
  - `unprocessed`: queue phía etl chưa attempt to import into their tables
  - `completed`: import into table của etl thành công. File mà đã đọc vào thành công ở phía ETL rồi thì ETL sẽ di chuyển file vào thư mục/directory này
  - `failured`: cannot import into table của etl (ko import được vào table thì sẽ không bàn tới chuyện queue status thành công hay thất bại). File mà đã đọc vào thất bại ở phía ETL rồi thì ETL sẽ di chuyển file vào thư mục/directory này

- Khi test `BatchExportEtlMasterQueueToAdrepo`
- Copy một dòng trong `get_master_queue` vào `input_adrepo_last_exported_update_time`
- Sau đó vào edit cái row vừa copy trong table `get_master_queue.update_micro_time` tăng thời gian lên
- Upload file lên s3 `adrepo-development/etl_fetch_data_queue`

---

Nếu không có file dữ liệu hợp lệ để xử lý, cập nhật status = 2 (Success) và ERROR_TYPE = 7.  
Câu này không đúng, chúng ta vẫn phải cho kết thúc với status = 8, status = 2 sẽ làm mất dữ liệu phía Adrepo; vì queue có status 2 sẽ được xử lý download file dữ liệu mới từ S3 (đang rỗng) và cập nhật mất đoạn dữ liệu tương ứng đã có trước đó ở kho lưu trữ dữ liệu của Adrepo (RedShift, BigQuery,...)

khi status = 2 nghĩa là phía bên mình sẽ kết thúc queue với 1 file dữ liệu được đặt trên S3
trong trường hợp này thì file sẽ chỉ có header, ko có record data liên quan

phía Adrepo có 1 batch tên là BatchInsertQueue và 1 batch tên BatchInsertBigQuery
2 batch này làm công việc lấy ds queue có status = 2 (nó hiểu là queueđã hoàn thành lấy dữ liệu mới từ API)  
nó lên S3 download file mới đang nằm ở S3 (lúc này ko chứa dữ liệu gì ngoài cái header)
và coi như đây là file chứa dữ liệu mới nhất  
do đó nó xóa đi dữ liệu cũ của khoảng ngày liên quan trong RedShift và BigQuery
để cập nhật dữ liệu mới bằng từ file S3 vừa download mới  
kết quả là đoạn dữ liệu đã tồn tại trong quá khứ bị update thành rỗng

nếu làm vậy thì ADrepo sẽ phải sửa để loại bỏ status = 2 và error_type = 7 ra khỏi đối tượng xử lý insert dữ liệu đang có ở các batch  
trong khi nếu status = 8, error_type = 7 họ không cần làm gì hết

### Batch GetAdvertiserList

đối tượng: `agency_id` list (account khách hàng của adrepo)

`BatchGetAdvertiserListFreakOut`

- for each agency => lấy `mInputPlatformAuths` theo agency id & dsp_type
- for each `mInputPlatformAuths` => get advertiser list
- export file to S3 `adrepo-development/master/harbest/{agency_id}/{input_platform_id}/advertiser/`

Trong `.run()` của batch chính có export status lên S3 `adrepo-development/master/get_advertiser_master_status/Freakout/` (vậy batch này update lên 2 chỗ trên S3)

```java
batchGetAdvertiserListFreakOut.exportStartedStateFileToS3();
batchGetAdvertiserListFreakOut.run();
batchGetAdvertiserListFreakOut.exportCompletedStateFileToS3();
```

### Batch InitializationGetReportQueueError

Reset status = 0 for report/master queues

`BatchInitializationGetReportQueueError` reset trạng thái của các report queue đang bị lỗi ở RDS ETL (cập nhật status = 8 -> status = 0) để thực hiện retry.

argument là dsp_types

Chạy mỗi giờ 1 lần vào phút 0 `0 * * * * java`

- tạo trước 0h là sẽ không retry (reset)
- queue type 3 lấy dữ liệu 40 ngày trước tạo lúc 11h đêm, nếu qua 0h mà lỗi thì sẽ không được retry. Batch retry chỉ xét type 3.
- queue type 2 nếu lỗi kiểu này thì khi check server thủ công hằng ngày sẽ retry thủ công

### checkProcessState.sh

Shell script `checkProcessState.sh` sẽ chạy mỗi giờ 1 lần vào phút 25 và sau 1 phút trong trường hợp server reboot.

Chell script này chạy trong `git bash` KHÔNG được vì `sh` is aliased to `bash`

- `UpdateReportQueueStatus.java`
  - Không có trong crontab nhưng `checkProcessState.sh` sẽ chạy file này
  - Cập nhật trạng thái cho các report queue ở RDS Adrepo/ETL. Hiện tại đang sử dụng để reset trạng thái queues (cập nhật status = 1 →「statusTo」) khi kiểm tra hoạt động của các process.

`UpdateMasterQueueStatus`

test batch này

```bash
cd /opt/ag/ag_batch/
touch BatchGetMasterTiktok.lock
cd /opt/ag/ag_batch/process_watcher/
cat batch_info # check file này có nội dung hay ko?
sh checkProcessState.sh
```

---

Looks up each batch name in `batch_info` (which defines `[batch_name] [limit_hour] [dsp_type]`). If the batch isn't listed in `batch_info`, it skips it.

Case 1: Orphaned Lock File (0 running processes) (Lines 39–55):

If a `.lock` file exists, but no matching Java process is running (e.g., the process crashed or was killed without cleaning up its lock):

- For `AdvertiserList` batches: Immediately deletes the `.lock` file.
- For `Master` or `Report` batches: Runs `UpdateMasterQueueStatus` or `UpdateReportQueueStatus` to reset stuck queues from status `1` (`DOWNLOADING`) back to `0` (`NOTPROCESS`) for today's queues (and marks older days' stuck queues as timeout error). If the DB update succeeds (`"Update Status is Success"`), it removes the `.lock` file.

### Batch Alert

`BatchAlertGetReportQueueState`, `BatchAlertGetMasterQueueState` => gởi email trong file `/opt/ag/ag_batch/alert_report_queue_state_receiver.txt`

 Kiểm tra số lượng / tỉ lệ các nhóm queues ở trạng thái bất thường, xuất message tương ứng.

- Với nhóm queues `Unfinished (non-error)`, nếu tồn tại (số lượng > 0) thì xuất message: `Delay (There are [<number_unfinished_queues>/<total_queues>] tasks that have not yet been executed)`

kết quả test: Người kiểm thử nhận được mail cảnh báo tương ứng.

### BatchImportAdrepoDailyUniqueAdvertiserListToETL

I believe the following table exists on the ETL side. It is used to bill Mr. Ilg for ETL usage fees, and the design involves inserting account information from AdRepo on a daily basis. My understanding is that AdRepo outputs a CSV to S3, which the ETL process then ingests and inserts into this table. However, it appears that no new records have been inserted into this table since July 6th. Please investigate whether the CSV ingestion is failing or if the CSV itself is not being generated.

`etl_adrepo.daily_unique_advertiser_list`

test insert file trên s3 `adrepo-development/etl_fetch_data_queue/daily_unique_advertiser_list/daily_unique_advertiser_list_2026-08.csv.gz` (tháng 11 thì insert file tháng 10)

chạy batch > vào database check

batch insert vào data base y chang file csv

---

`BatchImportAdrepoDailyUniqueAdvertiserListToETL` is a monthly batch job that imports the previous month's daily unique advertiser list from S3 into the ETL database (`daily_unique_advertiser_list` table) and sends an email notification with the import status.

s3 path sẽ tự động lấy tháng trước (current mont - 1)

### `BatchBackupEtlRds`

cho test chạy sau cùng vì sẽ reset database

sau khi chạy test thì lên s3 chụp hình

`BatchBackupEtlRds` is a database maintenance batch job that backs up queue tables from the ETL Adrepo RDS database to S3 and then purges records older than 30 days from those tables.

It loops through 14 queue tables in the ETL_ADREPO database:

get_master_queue

13 DSP report queue tables: get_report_queue_bypass, get_report_queue_freak_out, get_report_queue_scale_out, get_report_queue_dbm, get_report_queue_imobile, get_report_queue_logicad, get_report_queue_twitter, get_report_queue_admatrix, get_report_queue_adcent, get_report_queue_line, get_report_queue_criteo, get_report_queue_outbrain, and get_report_queue_tiktok.

Uploads the `.sql.gz` dump file to S3 at: `<S3_BACKUP_RDS><ETL_RDS_DB_NAME_ETL_ADREPO>/<yyyy-MM-dd>/<dumpFileName>`

Only if the backup and S3 upload succeed for that table, it deletes rows where `created_date` is older than 30 days ago

### Other Batches

`BatchInitializationGetReportQueueError`

Class `AbstractBatchMaster` không liên quan đến việc lấy master. It contains logic to parse command-line arguments passed into the batches. It is inherited by batch get master data & batch get advertiser list.

Class `AbstractBatch` contains the Logger objects and the methods to print logs.

Khi test `BatchRemoveTemporaryFile` chỉ cần cho chạy start & finish.

khi test `BatchUpdateTokenOutbrain` chạy batch > select trong table `m_input_platform_auth` sẽ thấy cái `auth_permanent_json.AccessToken` được update mới (and `updated_at`).

---

`BatchIgnoreUnprocessedReportQueue`

test batch này lên wiki đọc

### Batch Processing

- Don't confuse batch processing vs stream processing.
  - Batch processing wait for data to accumulate. Tới một mốc thời gian thì xử lý một lượt.
  - Stream thì one by one, vừa có cái mới là xử lý ngay lập tức, không chờ.

Each time you start a batch job, a batch processor instance picks up the job and processes it.

When a batch processor job begins, its batch processor instance is locked until the process is completed or terminated. A **lock file** (`<instanceName>.lock`)) is created in the $home folder. When the batch job is stopped or completed, the lock file is deleted. If the instance crashes, then the lock file remains in the $home folder, but it will not prevent the same batch instance from being started.

- lock file được tạo dựa trên name của batch nên mỗi thời điểm chỉ có duy nhất một batch tên `BatchGetMasterTiktok` chạy được thôi.
- nếu lock file exit thì batch không chạy, batch chạy xong thì delete lock file

### Entity & DAO

`AbstractEntity` contains fields: `deleted`, `createdBy`, `createdAt`, `updateBy`

Inside entity classes, we can have ENUM classes.

`GetMasterQueue` contain no fields, only ENUM and methods. The fields is inside `AbstractGetMasterQueue`

---

`AbstractGetReportQueueDao`

`AbstractGetReportQueueDaoTest` only tests pure string-building helper methods (`genSql...`, `build...Sql`) that don't touch a database.

`AbstractGetReportQueueDao` is `abstract` (and `AbstractGetReportQueue` is also `abstract` and cannot be instantiated by `convertRsToReportQueueList`). `AbstractGetReportQueueDaoContainerTest` already sets up a concrete `TestGetReportQueueDao` (`dao`) and a concrete `TestGetReportQueue` entity class wired up to the MySQL test container for you—all you have to override are `getTableName()` and `getTableFixtures()`

### Batch Logging

Apache Log4j version `1.2`; [documentation](https://logging.apache.org/log4j/1.x/)

In Log4j, a `category` (also commonly referred to as a "logger") is essentially the named channel or routing rule that your Java code uses to send messages.

When you write `log4j.category.<Name> = <LEVEL>, <AppenderAlias>`, you are defining three things:

1. The Name: The string your Java code uses to find this rule (e.g., "AdwordInfoLogger" or `org.seasar`)
2. The Level: The minimum severity of messages this channel will accept (e.g., `INFO`, `ERROR`, `DEBUG`)
3. The Appender Alias: A short, custom label linking this category to a specific destination (e.g., `ADIA` or `C`)

An appender defines the physical destination where the log messages will actually be written, as well as how they should be formatted. In your configuration, appenders are defined using `log4j.appender.<AppenderAlias> = <AppenderClass>`.

```txt
# 1. THE CATEGORY: Creates a channel named "AdwordInfoLogger", accepts "INFO" level messages and above, and routes them to an appender nicknamed "ADIA".
log4j.category.AdwordInfoLogger=INFO,ADIA

# 2. THE APPENDER TYPE: Defines "ADIA" as a file writer that rolls over daily.
log4j.appender.ADIA=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ADIA.encoding=UTF-8
log4j.appender.ADIA.DatePattern='.'yyyy-MM-dd
log4j.appender.ADIA.Append=true

# 3. THE APPENDER DESTINATION: Tells "ADIA" exactly where to save the file on your server.
log4j.appender.ADIA.File=/opt/ag/logs/adword/adword-info.log

# 4. THE APPENDER FORMATTING: Defines the specific layout pattern (Date, Thread, Message) for the text inside the file.
log4j.appender.ADIA.layout=org.apache.log4j.PatternLayout
log4j.appender.ADIA.layout.ConversionPattern=%-5p %d [%t] %m%n
```

In my project, there is only two levels `INFO` & `ERROR`, không có level `DEBUG`.

Class `LogUtils` is a custom class. We only use methods `error()` & `info()`. We do not use the other methods.

An Apache `Logger` object instanct will prints to the log file  (and optionally the console depending on how Log4j appenders are configured in `log4j.xml` or `log4j.properties`).

## ETL Harbest Web API

Play framework uses `Google Guice` as its default dependency injection (DI) framework.

- Khi request gởi tới, `Guice` will `new` a controller object & inject all dependencies mà controller object cần. Sau đó `Guice` hands over the controller object for the Play Framework.
- Before executing the controller's logic, Play looks at the `.index()` method and sees the `@Security.Authenticated(LoginAuthenticator.class)` annotation sitting right above it.
  - Instead of calling `.index()` immediately, Play pauses the request and calls the `LoginAuthenticator` first.
- If the authenticator fails (for example, if the tokens are missing or invalid), it blocks the request and immediately returns an `error.unauthorized` response. In this scenario, Play never calls `.index()`.
- If the authenticator succeeds, then Play finally triggers the `.index()` method to bind the form data, query the database, and return the `MAgency` list.

Hàm ''generateBaseJson()'' dùng ''base.vm''

---

- web api chỉ có 2 chức năng chính:
  1. đăng ký POST (và edit `PUT`) thông tin chứng thực cho tài khoảng cha
  2. lấy danh sách ad account của tài khoảng cha

- batch cũng có chạy mỗi ngày lấy danh sách ad account của tài khoản cha cập nhật lên s3 giống y chang bên web api
- chủ yếu để cập nhật danh sách ad account luôn mới nhất

### Database

Khi gởi request dùng `token_key` & `token_secret` đi vào table `m_api_token` lấy ra: `login_user_id` và `contract_company_id`

`m_agency` chứa `contract_company_id`

Trong `m_login_user` chứa `contract_company_id`

`input platform auth` cũng chứa `contract_company_id`

`updated_by` là `m_login_user`

### Request Authentication

All the authentication checking happen before the first line of the controller is run.

In `MAdvertiserController.java`, the `create()` method is annotated with:

```java
@Security.Authenticated(LoginAuthenticator.class)
public Result create() { ... }
```

In Play Framework, `@Security.Authenticated` wraps the controller action in an interceptor. Play executes `LoginAuthenticator.getUsername(ctx)` before invoking `create()`:

1. `LoginAuthenticator.getUsername(Http.Context ctx)` is called by Play.
2. It calls `.getLoginUserId(ctx)`:
   - Queries `m_api_token` (`where deleted = 0`) to find `login_user_id`.
   - Checks `m_contract_company` for `mLoginUser.getContractCompanyId()` has `contract_status = 1` (`AVAILABLE`). If the company is suspended or deleted, authentication fails (`returns null`).
3. Next, `getUsername(ctx)` calls `.checkRole(ctx, loginUserId)` which runs `mLoginUserService.isApiAccessPermittedByLoginUserId(uri, method, loginUserId)` against `m_api_authority`, `m_role`, and `m_login_user_role_relation`.
4. Decision:
   - If any step above returns `null` or `false`, Play immediately calls `BaseAuthenticator.onUnauthorized(ctx)`, returning the `{"data":[{"error":"Unauthorized"}]}` response without ever running any line of code inside the controller.
   - Only if all steps succeed does Play proceed to the first line of code inside the controller.

- `getUsername(ctx)` return `loginUserId`, not the user name. If the method returns any valid `String loginUserId`, the framework considers the user authenticated successfully and proceed to execute the controller logic.
- If the method returns `null` (because the user ID is missing or the role check fails), the framework considers the authentication failed. Play Framework automatically triggers `BaseAuthenticator.onUnauthorized(Http.Context)`. This method then returns your standard `401 Unauthorized` JSON response and completely halts the request.

---

After the request's API token, user (`login_user_id = 100011`), and contract company (`contract_company_id = 10011`) all succeeded, it can still fail to to pass the final step: checking route permissions in `m_api_authority`:

Specifically, the query in `IsApiAccessPermittedByLoginUserId.sql` checked whether `login_user_id = 100011` has permission to `POST` to `/mAdvertiser/`, and either found no row or `post_authorized` was `0`.

Check what is currently in `m_api_authority` and `m_login_user_role_relation`

```sql
-- 1. Check what role_id user 100011 has
SELECT * FROM m_login_user_role_relation WHERE login_user_id = 100011 AND deleted = 0;

-- 2. Check existing permissions for /mAdvertiser/ or /mAgency/ (for comparison)
SELECT * FROM m_api_authority WHERE uri LIKE '%mAdvertiser%' OR uri LIKE '%mAgency%';
```

Insert a row for `/mAdvertiser/` using the same `role_id` that `/mAgency/` uses (or `-1`, which grants access to all roles):

```sql
INSERT INTO m_api_authority (
  role_id, uri, get_authorized, post_authorized, put_authorized, delete_authorized,
  deleted, version, created_by, created_at, updated_by, updated_at
) VALUES (
  -1, '/mAdvertiser/', 0, 1, 0, 0,
  0, 1, 'system', NOW(), 'system', NOW()
);
```

Once that query returns a row with `postAuthorized = 1`, your Postman request will pass authentication!

### Controller & Form

`Forms` are responsible for capturing, filtering, and validating raw data coming from HTTP requests (the "outside world") before it touches your core application logic. Forms contain specific validation logic to ensure user input is safe and correct.

Play framework's `FormFactory` maps HTTP data to the form objects such as `MAdvertiserPostForm`.

---

The controller binds the request using `ClassFieldManager`.

```java
// MAdvertiserController.java
Form<MAdvertiserPostForm> form = formFactory.form(MAdvertiserPostForm.class)
	.bindFromRequest(new ClassFieldManager(MAdvertiserPostForm.class)
	.getAllowedFields());
if (form.hasErrors()) {
  return badRequest(form);
}
```

`ClassFieldManager.java` scans all fields and methods of `MAdvertiserPostForm` and its superclasses, excluding any field whose getter/setter/field has `@JsonIgnore`.

`ClassFieldManager` sees `@JsonIgnore` on `getNote()`, adds `"note"` to `ignoredFields`, and excludes it from `getAllowedFields()`. Play's `bindFromRequest` refuses to bind `"note"` even if the client sends it.

---

`if (form.hasErrors())` checks whether any **type-binding or form-level validation errors** occurred during `.bindFromRequest(...)`.

Specifically, when `.bindFromRequest(...)` runs, Play performs **3 checks** on the incoming JSON request body (filtering to only non-`@JsonIgnore` fields via ClassFieldManager.java, which for `MAdvertiserPostForm` are `agencyId` and `name`):

step 1 Data Type Binding Errors

Play attempts to convert the JSON values into the Java field types declared in `AbstractMAdvertiserPostForm.java`:

- `agencyId` → `Long` (e.g., if you send `"agencyId": "abc"`, binding fails with an `error.invalid` error on `agencyId`).
- `name` → `String`

step 2 Field Constraint Annotations

Play checks the validation annotations placed on the fields in AbstractMAdvertiserPostForm.java:

- `agencyId`: `@Max(Long.MAX_VALUE)` and `@Min(Long.MIN_VALUE)`
- `name`: `@MaxLength(value = 200, message = "error.maxLength")` (fails if `name` is longer than 200 characters)

step 3 The Form's `validate()` Method

Because `MAdvertiserPostForm.java` is annotated with `@Validate` and implements `Validatable<List<ValidationError>>` (via BaseForm.java), Play automatically calls `MAdvertiserPostForm.validate()`:

- Checks that `agencyId` is not `null` (`error.required`).
- Checks that `name` is not `null` (`error.required`).

`@Validate` (from `play.data.validation.Constraints.Validate`) is a Play Framework class-level constraint annotation that tells Play's form validator: "After binding the request fields to this class, automatically call this class's `validate()` method."

- **Requires `Validatable` interface:** For `@Validate` to work, the class must implement `play.data.validation.Constraints.Validatable<List<ValidationError>>` (which MAdvertiserPostForm.java inherits from BaseForm.java).
- Triggers `validate()` during `bindFromRequest(...)`: When MAdvertiserController.java calls:

```java
Form<MAdvertiserPostForm> form = formFactory.form(MAdvertiserPostForm.class)
    .bindFromRequest(...);
```

- Play first checks **field-level annotations** (`@Max`, `@Min`, `@MaxLength`), and then—because `@Validate` is present on the class—calls MAdvertiserPostForm.validate() (lines 60–69).
- What happens if you remove `@Validate`? If `@Validate` were removed from `MAdvertiserPostForm`, Play would ignore the `validate()` method on lines 60–69 completely! Only field-level annotations (`@MaxLength`, `@Max`, `@Min`) would run, and missing required fields (`agencyId == null` or `name == null`) would not be caught by `form.hasErrors()`.

---

```java
MAgencyPostForm mAgencyPostForm = form.get();
List<ValidationError> validationErrors = this.validateOnCreate(mAgencyPostForm);
if (validationErrors != null && !validationErrors.isEmpty()) {
  return badRequest(form, validationErrors);
}
```

- `if (form.hasErrors())` purely checks the **format, data types, length, and required fields** of the incoming JSON request without touching the database.
- `validateOnCreate(mAdvertiserPostForm)`: Runs **after** `form.hasErrors()` passes, to perform **database/business logic validation** (such as checking if `agencyId` actually exists in the `m_agency` table on lines 125–128).

When `validateOnCreate` returns `new ValidationError("agencyId", "error.invalid")`, it gets converted into `"data": [{"agencyId": "Invalid value"}]` in 4 steps:

**Step 1: `create()` passes `validationErrors` to `badRequest(...)`**

```java
List<ValidationError> validationErrors = validateOnCreate(mAdvertiserPostForm);
if (validationErrors != null && !validationErrors.isEmpty()) {
  return badRequest(form, validationErrors);
}
```

Step 2: `BaseController.generateErrorJson(...)` converts `ValidationError` to `{"agencyId": "Invalid value"}`

In BaseController.java, `badRequest(form, errors)` calls `BaseController.generateErrorJson(validationError)`:

```java
  protected static String generateErrorJson(@NonNull ValidationError validationError) {
    return Json.asciiStringify(Json.toJson(new HashMap<String, String>() {
      {
        put(validationError.key(), apply(validationError.message(), ...));
      }
    }));
  }
```

- **`validationError.key()`** is `"agencyId"`.
- **`validationError.message()`** is `"error.invalid"`, which is passed into `BaseController.apply("error.invalid")`.

Step 3: `BaseController.apply(...)` looks up `"error.invalid"` in `conf/messages`

`BaseController.apply(...)` uses Play's `MessagesApi` (i18n) to translate the message key `"error.invalid"` based on the request's language:

- In `conf/messages` (default / English)
- In `conf/messages.ja` (Japanese)

Since the default language in common.conf is `"en"`, `"error.invalid"` becomes `"Invalid value"`, producing the JSON string `{"agencyId":"Invalid value"}`.

Step 4: `generateBaseJson(...)` wraps it in `"data": [ ... ]` using `base.vm`

Finally, `BaseController.generateBaseJson(...)` puts that list of error JSON strings into the `$list` variable of the Velocity template **conf/templates/base.vm**:

```txt
{
"data": [
#foreach ($json in $list)
#if($velocityCount > 1)
,
#end
$json
#end
],
...
```

---

`censorForm()` is a security and permission-masking mechanism defined in `AbstractLoginAuthenticator.java`

It prevents a user/client from setting or modifying fields/columns that their account role is not permitted to change (based on `m_api_disabled_column`).

Even if a user injects unauthorized fields or parameters into the JSON request body, `censorForm(...)` scrubs or resets them to their default values before the business logic processes and saves the data.

### Velocity Template Engine

The `BaseController` uses the Apache Velocity engine (specifically the `base.vm` template) to format and generate the foundational JSON structure for all of your API responses.

`BaseController` có 2 methods `ok()`. Một cái nhận a single `Object entitiy`. Cái kia nhận `List<?> entities` (`MInputPlatformAuthController:1864`).

The `BaseController` injects several variables into the Velocity context during execution

- `$entity`: A Java Map representation of the database record (in this case, an MAgency instance)
- `$disabledColumnStore`: An instance of your security store that checks whether a user has permissions to view a specific column
- `$nullTool`: A helper utility to safely check for null values without triggering template errors
- `$list`: A list of evaluated entity JSON strings (used in base.vm)
- `$paging`: A serialized JSON object containing page count, offset, and navigation metadata

Template engines like Apache Velocity are most commonly known for generating dynamic HTML for web pages. However, fundamentally, a template engine is just a text-generation tool. It merges dynamic data into a static blueprint to output plain text—which means it can just as easily generate XML, SQL, or, in the case of your API, JSON.

`base.vm` acts as the global, foundational wrapper for every single response your API sends back to the client (who sent request).

Template nằm trong `conf/templates/generated`

#### Rendering pipeline

It is a two-stage Velocity rendering pipeline inside `BaseController.java`:

1. Stage 1 (`generated/mAdvertiser.vm`) renders each individual entity into a JSON object string (e.g. `{"advertiserId": 1, "name": "..."}`).
2. Stage 2 (`base.vm`) wraps that list of rendered entity JSON strings inside the outer response envelope (`{"data": [ ... ], "request": { ... }}`).

Here is the step-by-step flow when `ok("generated/mAdvertiser.vm", mAdvertiser, form)` is called:

Stage 1: Render the Entity with `generated/mAdvertiser.vm`

In `BaseController.ok(...)`:

1. Single objects are wrapped into a 1-element list (`Collections.nCopies(1, entitiy)`) so single-item and list endpoints share the exact same logic.
2. For each entity (`mAdvertiser`), it converts the Java object into a `Map<String, Object>` and passes three variables into the Velocity context:
   - `$entity` → the `mAdvertiser` fields map (`advertiserId`, `contractCompanyId`, `agencyId`, `name`, `companyJson`, `note`, `deleted`)
   - `$nullTool` → checks if a field is non-null (`$nullTool.isNotNull(...)`) so `null` fields are omitted
   - `$disabledColumnStore` → checks `m_api_disabled_column` permissions for the current user (`$disabledColumnStore.isNotDisabled(...)`) to hide or replace restricted columns with default values
3. Velocity evaluates `mAdvertiser.vm` and adds the resulting JSON string to `jsonizedEntities`:

---

Stage 2: Wrap inside `base.vm`

Next, line 471 calls `generateBaseJson(jsonizedEntities, form.get(), pagingDto)`:

1. It creates a new `VelocityContext` and sets:
   - `$list` → `jsonizedEntities` (the list of JSON strings produced by `mAdvertiser.vm` in Stage 1)
   - `$request` → `Json.toJson(form)` (the input parameters you sent in your request body)
   - `$paging` → `Json.toJson(pagingDto)` (only present for paginated list endpoints)
2. Velocity evaluates `base.vm` to a `writer` (giống như khi evaluate `mAdvertiser.vm` vào một `writer`).
3. Finally, it parses and formats the combined string (`Json.asciiStringify(Json.parse(writer.toString()))`) and returns the final HTTP `200 OK` JSON response.

---

```java
    // VIEWの生成処理
    Velocity.init();
    List<String> jsonizedEntities = new ArrayList<>();
    entities.stream().forEach(entity -> {
      @SuppressWarnings("unchecked")
      Map<String, Object> map = Json.fromJson(Json.toJson(entity), Map.class);
      for (Map.Entry<String, Object> entry : map.entrySet()) {
        if (entry.getValue() == null) {
          continue;
        }
        if (String.class.equals(entry.getValue().getClass())) {
          entry.setValue(entry.getValue().toString().replace("\"", "\\\""));
        }
      }
      StringWriter writer = new StringWriter();
      VelocityContext context = new VelocityContext();
      context.put("nullTool", new NullTool());
      context.put("entity", map);
      context.put("disabledColumnStore", getDisabledColumnStore());
      Velocity.evaluate(context, writer, "", entityTemplate);
      jsonizedEntities.add(writer.toString());
    });
    return Controller.ok(generateBaseJson(jsonizedEntities, form.get(), pagingDto));
```

1. `StringWriter writer = new StringWriter();` Creates an in-memory text buffer (`StringWriter`) to capture the output of the Velocity template engine for the current `entity`.
2. `Velocity.evaluate(context, writer, "", entityTemplate);` Runs the Velocity template (such as mAdvertiser.vm) using those variables and writes the resulting JSON text into `writer`. At this moment, `writer` holds a string like:

```json
{
  "advertiserId": 10,
  "contractCompanyId": 10011,
  "agencyId": 1,
  "name": "Sample Advertiser",
  "deleted": false
}
```

step 3: `jsonizedEntities.add(writer.toString());` Converts the `StringWriter` buffer into a regular Java `String` (`writer.toString()`) and adds it to the `List<String> jsonizedEntities` collection.

After the loop finishes for all `entities`, `jsonizedEntities` holds a `List<String>` of all the individual entity JSON objects, which is then passed to `generateBaseJson(jsonizedEntities, ...)` to be inserted into the `"data": [ ... ]` array in `base.vm`.

#### entity.vm

Một instance của class `MAdvertiser` được truyền vào `mAdvertiser.vm`. Cái `MAdvertiserPostForm` không được truyền vào `.vm`. Do not confuse Entity vs Form classes.

- In BaseController.java, before the entity is passed to the Velocity template (mAdvertiser.vm), it is first converted into a `Map` using Jackson (`Json.toJson(entity)`).
- In MAdvertiser.java, `getContractCompanyId()` is annotated with `@JsonIgnore` (along with `getCompanyJson()` and `getNote()`).
- Because of `@JsonIgnore`, Jackson strips `contractCompanyId` when serializing `MAdvertiser` to the map. When Velocity evaluates `#if($nullTool.isNotNull($entity.contractCompanyId))` in mAdvertiser.vm, `$entity.contractCompanyId` is `null`, so the block is skipped.

---

Even if `@JsonIgnore` is removed, mAdvertiser.vm also checks:

```txt
#if(!$disabledColumnStore || $disabledColumnStore.isNotDisabled("contractCompanyId"))
```

If the authenticated user's role has `contractCompanyId` marked as disabled in `disabledColumnStore` (via `LoginAuthenticator`), it will also be omitted unless a default value is configured.

#### disabledColumnStore

`disabledColumnStore` (implementing `IDisabledColumnStore.java`) is a role-based field-level permission / column masking mechanism. Even when a user has permission to call an API endpoint (e.g. `GET`, `POST`, `PUT`), their role might restrict them from **reading** or **modifying** specific fields (columns) on that endpoint.

Where the data comes from (Database)

It is backed by the `m_api_disabled_column` table (`MApiDisabledColumn.java`) and queried via findListByLoginUserId.sql:

- A user (`m_login_user`) belongs to one or more roles (`m_login_user_role_relation` → `m_role`, plus default role `-1`).
- Each role has endpoint permissions in `m_api_authority` (`uri`, `get_authorized`, `post_authorized`, `put_authorized`, `delete_authorized`).
- Linked to `m_api_authority` is `m_api_disabled_column`, which lists specific field names (`name`) that are **disabled (forbidden)** for that role on that URI/HTTP method, along with an optional `default_value`.

---

How `disabledColumnStore` is built

In `AbstractLoginAuthenticator.java`, `getDisabledColumnStore()` returns an `IDisabledColumnStore` object that lazily loads the disabled columns for the current request's `(URI, HTTP Method, loginUserId)` into a `Map<String, MApiDisabledColumn>` keyed by column name, and provides 3 methods:

- `isDisabled(columnName)`: returns `true` if the column is restricted for this user on this endpoint.
- `isNotDisabled(columnName)`: returns `true` if the user is allowed to use/see the column.
- `getDefaultValue(columnName)`: returns the fallback value configured in `m_api_disabled_column.default_value` (or `null` if none).

---

step 3 How it is used in the application (Two places)

A. On Input (Request Body Censoring on `POST` / `PUT`)

In controllers like MAdvertiserController.java, before saving form data, the controller calls:

```java
mAdvertiserPostForm = (MAdvertiserPostForm) loginAuthenticator.censorForm(
    MAdvertiserPostForm.class, mAdvertiserPostForm, getDisabledColumnStore());
```

`censorForm(...)` (AbstractLoginAuthenticator.java) uses reflection to loop through every field in the form. If `disabledColumnStore.isDisabled(fieldName)` is `true`, it **overwrites** whatever the user sent in the request with `disabledColumnStore.getDefaultValue(fieldName)` (or `null`), preventing unauthorized users from setting restricted fields.

B. On Output (Response JSON Masking via Velocity Templates)

In BaseController.java, `disabledColumnStore` is injected into the Velocity context:

```java
context.put("disabledColumnStore", getDisabledColumnStore());
```

Then, in Velocity templates like mAdvertiser.vm:

```txt
#if($nullTool.isNotNull($entity.advertiserId))
    #if(!$disabledColumnStore || $disabledColumnStore.isNotDisabled("advertiserId"))
        ...
        "advertiserId": $entity.advertiserId
    #elseif($disabledColumnStore.getDefaultValue("advertiserId"))
        ...
        "advertiserId": ${disabledColumnStore.getDefaultValue("advertiserId")}
    #end
#end
```

- If the column is **not disabled**, it outputs the real value (`$entity.advertiserId`).
- If the column **is disabled** and has a `defaultValue` in DB, it outputs the masked/default value instead.
- If the column **is disabled** and has **no** `defaultValue` (`null`), the field is completely omitted from the response JSON.

#### base.vm

`base.vm` is the master Apache Velocity template used by `BaseController.generateBaseJson(...)` to construct the top-level JSON structure for **every API response** (both success and error responses).

```txt
"data": [
#foreach ($json in $list)
#if($velocityCount > 1)
,
#end
$json
#end
],
```

- `$list`: Passed from `BaseController.generateBaseJson(...)`.
  - On a **success response** (`ok(...)`), `$list` is `jsonizedEntities` (the list of JSON strings rendered by templates like mAdvertiser.vm).
  - On an **error response** (`badRequest(...)`, `unauthorized(...)`, etc.), `$list` is `jsonizedErrors` (e.g. `[{"agencyId": "Invalid value"}]` or `[{"error": "Unauthorized"}]`).
  - On a **`notFound(...)` response**, `$list` is `null`, so the loop doesn't run and it outputs `"data": [],`.
- `#foreach ($json in $list)`: Loops over each JSON string in `$list`.
- **`#if($velocityCount > 1) , #end`**: `$velocityCount` is Velocity's built-in 1-based loop counter (`1, 2, 3...`). This outputs a comma `,` **before every item except the first one** (`$velocityCount > 1`) so that the JSON array is valid without a trailing comma.
- **`$json`**: Outputs the raw JSON object string for that item.

```txt
#if($paging)
"paging": $paging,
#end
```

- **`$paging`**: Only provided by paginated list endpoints (like `GET /mAgencies/`), where `BaseController` passes a `PagingDto` serialized to JSON (containing `count`, `totalCount`, `page`, `lastPage`, `orderby`, `sort`).
- **`#if($paging)`**: If `$paging` is present (not `null`), it adds `"paging": { ... },` to the response. For single-item endpoints like `POST /mAdvertiser/`, `$paging` is `null`, so the `"paging"` key is completely omitted.

```txt
"request":
#if($request)
$request
#else
{}
#end
```

- `$request`: The bound request `Form` serialized to JSON (`Json.toJson(form)` in BaseController.java), echoing back the parameters the client sent (excluding `@JsonIgnore` fields).
- **`#if($request) ... #else {} #end`**:
  - If a form was bound (e.g. in `create()`, `update()`, `read()`), it outputs the serialized form JSON (e.g. `{"agencyId": 1, "name": "Sample"}`).
  - If no form exists (for example, when `LoginAuthenticator` rejects a request with `401 Unauthorized` before the controller runs), `$request` is `null`, so it falls back to outputting an empty JSON object `{}`.

### Web api's Role-Based Access Control (RBAC)

`m_login_user.role_type` is a business/organization tier indicator, completely _separate_ from the API permission tables (`m_role`, `m_login_user_role_relation`, `m_api_authority`).

As defined in `MNotificationSetting.java`, `role_type` represents the organization level of the user:

- `1` (`ADMIN`): System Administrator (管理者)
- `2` (`CONTRACT_COMPANY`): Contract Company user (契約企業 — bound to a `contract_company_id`)
- `3` (`AGENCY`): Agency user (代理店 — bound to both `contract_company_id` and `agency_id`)

- `m_login_user.role_type` is not used for API authorization or `disabledColumnStore`
- `m_login_user.role_type` is never checked during API access authorization (`IsApiAccessPermittedByLoginUserId.sql`) or column masking (`findListByLoginUserId.sql`).
- Instead, API permissions and `disabledColumnStore` exclusively use the RBAC relational tables: `m_login_user` → `m_login_user_role_relation` (`login_user_id`, `role_id`) → `m_role` (`role_id`) → `m_api_authority` (`role_id`, `uri`) → `m_api_disabled_column` (`api_authority_id`).

---

In a standard Role-Based Access Control (RBAC) database design, table `m_role` defines what roles exist, while table `m_login_user_role_relation` assigns those roles to users (a many-to-many join table).

Table `m_role` defines the roles themselves (e.g., "System Admin", "Contract Company Editor", "Agency Read-Only"). Model: `AbstractMRole.java`.

- `role_id` (PK): Unique ID of the role (e.g., `1`, `2`, or `-1` for default).
- `role_type`: Which organization tier this role belongs to (`1`: Admin, `2`: Contract Company, `3`: Agency).
- `name`: Display name of the role.
- `note`: Description of the role.

`m_api_authority` points to **`m_role.role_id`** to define which endpoints (`uri`) and HTTP methods (`get_authorized`, `post_authorized`, etc.) that role is allowed to access.

step 2 `m_login_user_role_relation` (User ↔ Role Join/Mapping Table)

Model: AbstractMLoginUserRoleRelation.java Links **a user (`m_login_user`)** to **one or more roles (`m_role`)**:

- `login_user_role_relation_id` (PK)
- `login_user_id` (FK → `m_login_user.login_user_id`)
- `role_id` (FK → `m_role.role_id`)
- `contract_company_id` & `agency_id`: Tenant scoping for the assignment.

Because this join table sits between `m_login_user` and `m_role`:

- One user can be assigned **multiple roles** (multiple rows in `m_login_user_role_relation` with the same `login_user_id`).
- Many users can share the **same role** (multiple rows with the same `role_id`).

How all 5 tables connect together

- `m_login_user`: Who the user is (`login_user_id`).
- `m_login_user_role_relation`: Which `role_id`(s) that `login_user_id` has.
- `m_role`: The role definition (`role_id`).
- **`m_api_authority`**: Which `uri` + HTTP methods (`GET`/`POST`/`PUT`/`DELETE`) that `role_id` can call.
- **`m_api_disabled_column`**: Which specific fields (`name`) are hidden or defaulted (`default_value`) for that `api_authority_id`.

---

- `role_id = -1` is a "global / default role" (applies to ALL logged-in users) regardless of whether the user has any rows in `m_login_user_role_relation` or `m_role`.
- Notice that in `IsApiAccessPermittedByLoginUserId.sql`, the second `SELECT` after `UNION` queries `m_api_authority.role_id = -1` directly without joining `m_role` or `m_login_user_role_relation`. That's why your user can call the API even without a role in `m_login_user_role_relation`!

---

Here is the complete end-to-end lifecycle of how RBAC works when you call an endpoint (e.g., `POST /mAgency/` or `PUT /mAgency/10/`) assuming you pass the authentication steps.

Step 4: Input Field-Level RBAC — "Which request fields can you set?" (`censorForm`)

Once inside the controller (on `POST` or `PUT`), after form binding and validation, the controller calls:

```java
formObj = loginAuthenticator.censorForm(FormClass.class, formObj, getDisabledColumnStore());
```

- `getDisabledColumnStore()` runs findListByLoginUserId.sql to fetch all `m_api_disabled_column` rows linked to the user's `m_api_authority` for the current URI and HTTP method.
- `censorForm` loops over every field in the Form object via Java reflection.
- If a field name is in `disabledColumnStore`, the value sent by the user is **overwritten** with `m_api_disabled_column.default_value` (converted to `Long`, `Integer`, `Boolean`, etc., or `null` if no default value is set).

---

Step 5: Tenant Data Isolation — "Which rows can you access?" (`BaseModelService`)

When the controller calls a service method like `mAgencyService.findById(agencyId)` or `findPagedList(...)`:

BaseModelService.java automatically calls `addAnyExpressionList(expressionList)`:

```java
if (this.hasContractCompanyId(modelClazz)) {
  MLoginUser mLoginUser = this.extractMLoginUser();
  expressionList.eq("contract_company_id", mLoginUser.getContractCompanyId());
}
```

Any model table that has a `contractCompanyId` column is automatically filtered by `WHERE contract_company_id = <logged_in_user's contract_company_id>`, preventing a user from reading or updating another company's data.

---

Step 6: Output Field-Level RBAC — "Which response fields can you see?" (Velocity `.vm`)

Finally, when the controller calls `ok("generated/mAdvertiser.vm", entity, form)`:

1. BaseController.java converts the entity to a `Map` (respecting `@JsonIgnore` on the model) and passes both `entity` and `disabledColumnStore` into Velocity.
2. The `.vm` template checks every field against `disabledColumnStore`:
   - **Not disabled**: outputs the real field value (`$entity.fieldName`).
   - **Disabled + has `default_value`**: outputs `${disabledColumnStore.getDefaultValue("fieldName")}`.
   - **Disabled + `default_value` is `NULL`**: skips the field completely so it never appears in the response JSON.

#### IsApiAccessPermittedByLoginUserId.sql

k

### m_login_user

Here is how `MLoginUser` relates to `contract_company_id` and `agency_id`, and the exact constraints enforced when you call any endpoint:

1. The Hierarchy: Contract Company → Agency → Advertiser

- `contract_company_id` (`NOT NULL`): Every `m_login_user` **must** belong to a `m_contract_company`.
- **`agency_id` (`NULLABLE`)**: `m_login_user.agency_id` is optional (`null` for Contract Company-level users; populated if the user represents a specific agency).

step 2 Constraints Enforced on `contract_company_id` (Strict & Automatic)

`contract_company_id` is **strictly enforced across the entire application** as the multi-tenant boundary:

1. **On Authentication (LoginAuthenticator.java)**:

- When you call any endpoint, `LoginAuthenticator` checks the user's `m_contract_company`:
- If the user's `contract_company_id` does not exist in `m_contract_company`, is soft-deleted (`deleted = 1`), or its `contract_status != 1`, the request is rejected with `401 Unauthorized`.

---

On Every Database Query (`GET` / `PUT` / `DELETE` via BaseModelService.java):

- Every service extends `BaseModelService<T>`. Whenever `findById`, `findList`, or `findPagedList` runs on any model that has a `contractCompanyId` field (like `MAgency`, `MAdvertiser`, `MInputPlatformAuth`, etc.), `addAnyExpressionList()` automatically appends:
- Constraint: A user can **never** view, update, or delete an Agency, Advertiser, or Auth record belonging to a different `contract_company_id` (it will return `404 Not Found` or `400 Bad Request`).

On Creation (`POST` in Controllers like MAdvertiserController.java & MAgencyController.java): Even if you pass a `contractCompanyId` in the JSON body, the controller ignores it and forces `contractCompanyId = mLoginUser.getContractCompanyId()` when inserting new rows.

---

Constraints Enforced on `agency_id` (Validated per Endpoint, NOT isolated by `m_login_user.agency_id`)

Surprisingly, **`m_login_user.agency_id` is NOT used by `BaseModelService` to restrict queries**! Instead, `agency_id` is constrained by **parent-child ownership under the user's `contract_company_id`**:

1. **`agencyId` must exist and belong to the user's `contract_company_id`**:

- When you call `POST /mAdvertiserNew/` (or `POST /mOnetimeApiToken/`, `POST /mInputPlatformAuth/`), you pass `agencyId` in the request body.
- The controller's `validateOnCreate` (MAdvertiserController.java) runs:
- Because `mAgencyService.findById(agencyId)` automatically filters by `WHERE agency_id = :agencyId AND contract_company_id = :userContractCompanyId`, if you pass an `agencyId` that doesn't exist or belongs to another `contract_company_id`, `mAgency` will be `null` and you will get **`400 Bad Request` (`"agencyId": "Invalid value"`)**.

Cross-entity consistency (`agencyId` ↔ `advertiserId` / `inputPlatformAuthId`):

- In endpoints like `POST /mOnetimeApiToken/` (MOnetimeApiTokenController.java), if you pass both `agencyId` and `advertiserId` (or `inputPlatformAuthId`), it validates that `mAdvertiser.getAgencyId().equals(form.getAgencyId())`. If they don't match, it returns `400 Bad Request`.

### HTTP response config

This project has a global HTTP filter that forces almost all responses to have `Content-Type: application/json`.

By default in Play Framework, `Controller.ok(String)` returns a response with `Content-Type: text/plain`. However, this project registers SessionFilter.java (enabled in common.conf), which intercepts **every response** after your controller returns and overwrites its MIME type to `application/json`:

```java
// MimeTypeの書き換え (SessionFilter.java lines 55-58)
if (!"OPTIONS".equals(method) && !"HEAD".equals(method) && !requestHeader.path().contains("swagger")) {
  result = ResultUtil.changeMineTypeOnResult(result, ContentType.APPLICATION_JSON.getMimeType());
}
```

And in BaseController.java, the `String` passed into `Controller.ok(...)` is produced by `generateBaseJson(...)` (BaseController.java), which renders base.vm into a JSON-formatted string.

---

You can call Play's `Controller.ok("any string here")` (or `ok("add new advertiser successfully!")`) instead of `BaseController`'s `ok(templatePath, entity, form)`.

- **The response body itself** will be whatever raw string you pass to `Controller.ok("...")` (because `SessionFilter` only changes the `Content-Type` header via ResultUtil.java, it does not parse or alter the body bytes).
- **However**, because SessionFilter.java unconditionally overwrites the `Content-Type` header to `application/json` (even if you chain `.as("text/plain")` in your controller), Postman will still see `Content-Type: application/json` in the response headers and try to pretty-print or validate the body as JSON unless:
  1. You switch the Postman response viewer tab from **JSON** to **Text/Raw**, or
  2. You update SessionFilter.java so it doesn't overwrite the `Content-Type` when one is already explicitly set (or for specific routes).

### Đăng ký chứng thực cho các PF có Oauth2

adrepo **không** có lưu token của khách hàng, mình mới có token và lưu token vào data base của mình. Adrepo redirect user về everrise để ERV lấy token

Nếu PF không có Oauth2 thì dùng endpoint `POST    /mInputPlatformAuth/`. Chỉ đơn giản là insert new record vào database. Muốn test endpoint này thì edit code `MInputPlatformAuthController #1054` loại bỏ logic `.verifyCredentialsAndProcessAuthPermanentDto()`.

Muốn biết PF nào có Oauth2, PF nào không thì vào enum `INPUT_PLATFORM_AUTH_TYPE` coi.

---

POST /mOnetimeApiToken/

Format của json body nếu gởi json

```json
{
  "agencyId": 2,
  "name": "eren",
  "companyJson": "{\"a\": \"b\"}",
  "note": "string note"
}
```

`validateOnCreate(mOnetimeApiTokenPostForm)`

- Checks if `agencyId` exists in the database (`MAgencyService.findById`). Returns `"error.invalid"` if not found.
- Verifies that `inputPlatformId` exists in `m_input_platform`. Ensures the platform is a valid OAuth platform (`inputPlatformAuthType.isHasOAuthMethod()`).

 Contract Limit & Availability (`mContractLimitHistory`):

- Checks that platform configuration limits exist (`MContractLimitHistoryService.findLatestOne()`).
- Ensures `inputPlatformId` is present in `inputPlatformAvailableIdJson` (if configured) and **not** in `inputPlatformUnavailableIdJson`.

Existing Auth vs New Auth Branching:

Case A: Updating Existing Auth (`inputPlatformAuthId != null`):

- Verifies that `MInputPlatformAuth` exists.
- Confirms that the auth's `agencyId` matches the request's `agencyId`.
- Confirms that the auth's `inputPlatformId` matches the request's `inputPlatformId`.

Case B: Creating New Auth (`inputPlatformAuthId == null`):

Advertiser Check: If `advertiserId` is provided, verifies it exists and belongs to the given `agencyId`.

Platform Application Settings (`PlatformApplicationDto`): Loads configuration settings and validates required OAuth credentials per platform type:

- Twitter: Requires `consumerKey`, `consumerSecret`, and `callbackUrl`.
- Facebook / Instagram: Requires `appId`, `appSecret`, and `callbackUrl`.
- Google Adwords: Requires `developerToken`.
- Yahoo Ads Search / Display: Requires `clientId` and `clientSecret`.
- Google Analytics / DBM: Requires `authPermanentJson` containing `clientId` and `clientSecret`.
- TikTok: Requires `authPermanentJson` containing `appId` and `secret`.

---

Có 2 cái re-direct url khác nhau

---

TikTok expects `auth_permanent_json` when you create the `m_onetime_api_token` to contain:

- `AppId`
- `Secret` (encrypted using AES)

The table `m_input_platform` (where `input_platform_id = 35`) has `platform_application_json` which specifies TikTok's `redirect_uri` (e.g. `http://localhost:9000/oauth/callback/` or whatever is registered in your TikTok Developer Portal App).

Sau khi tạo one time token key thì call

`http://localhost:9000/oauth/auth/?onetimeTokenKey=tiktok-test-token-001`

Your backend looks up `onetimeTokenKey`. It issues an HTTP 302 redirect to TikTok's OAuth page: `https://ads.tiktok.com/marketing_api/auth?app_id=...&state={"OnetimeTokenKey":"tiktok-test-token-001"}&redirect_uri=...`

Once you click Confirm, TikTok automatically redirects your browser to the configured `redirect_uri` (your backend callback): `http://localhost:9000/oauth/callback/?auth_code=TIKTOK_AUTH_CODE_HERE&state=%7B%22OnetimeTokenKey%22%3A%22tiktok-test-token-001%22%7D`

What your backend executes automatically:

- Extracts `onetimeTokenKey` from `state`.
- Exchanges `auth_code` with TikTok for a real `accessToken` via `tiktokService.fetchAccessToken(...)`.
- Fetches your TikTok user info via `tiktokService.fetchUserInfo(...)`.
- Saves a new record into `m_input_platform_auth` with status `AVAILABLE` (`1`).
- Executes our `finally` block to **soft-delete** `m_onetime_api_token` (`deleted = 1`).
- Redirects your browser to oauth_redirect_url with: `https://httpbin.org/get?success=true&inputPlatformAuthId=NEW_ID&onetimeTokenKey=tiktok-test-token-001`

how to verify

```sql
-- 1. Verify token was soft-deleted
SELECT onetime_token_key, deleted 
FROM m_onetime_api_token 
WHERE onetime_token_key = 'tiktok-test-token-001';
-- -> deleted should be 1

-- 2. Verify new platform auth record was inserted
SELECT input_platform_auth_id, input_platform_id, platform_auth_status, auth_permanent_json 
FROM m_input_platform_auth 
ORDER BY input_platform_auth_id DESC LIMIT 1;
-- -> platform_auth_status should be 1 (AVAILABLE)
```

---

twitter là OAuth 1.0a

lỗi `PlatformUserId has been already registered.`

In MInputPlatformAuthController.java#L574-578

The application checks whether an active record with the same agencyId, inputPlatformId, and PlatformUserId already exists in the database:

```sql
SELECT *
  FROM m_input_platform_auth
 WHERE m_input_platform_auth.agency_id = :agencyId
   AND m_input_platform_auth.input_platform_id = :inputPlatformId
   AND m_input_platform_auth.auth_permanent_json->"$.PlatformUserId" = :platformUserId
   AND m_input_platform_auth.deleted IS false;
```

### Webapi Logging

Before deploying, back up webapi.log (`/opt/etl-harbest-webapi/webapi.log`) to S3 (`s3://adrepo-etl/etl-harbest-webapi/logs/`)

According to `logback.xml` and `application.conf`, the full log is written to: `webapi.log` (directly in your project root folder: `c:\Users\anhao\Desktop\document\etl-harbest-practice\webapi.log`)

---

According to logback.xml, the log file uses a daily rolling policy (`TimeBasedRollingPolicy`):

1. Current Day's Log: All logs for today are appended to webapi.log in your project root (`c:\Users\anhao\Desktop\document\etl-harbest-practice\webapi.log`). Restarting the server on the same day does not overwrite it; it keeps appending.
2. Daily Rotation & Backup Location: When the date changes (at midnight, or on the first log event of a new day), the previous day's `webapi.log` is automatically compressed and archived in the **same project root directory** with the date in the filename:
   - `webapi.log.YYYY-MM-DD.gz` (for example: `webapi.log.2026-11-24.gz`)
3. Retention (`maxHistory`): It keeps up to **30 days** of `.gz` backup files in that folder and automatically deletes backups older than 30 days.

(Note: The folder location is controlled by `charybdis.webapi.logdir = "./"` in application.conf, so both `webapi.log` and all `.gz` backups are stored in your project's root folder unless you change that path).

Có một cái crontab làm việc backup log files đã được zip lên s3. Crontab này được bật một lần duy nhất lúc bật máy EC2 lên, không cần phải tắt và bật lại lúc deploy.

### Pearl Auto-generated Classes

`AbstractMAdvertiserPostForm.java` is an auto-generated class containing all columns from the `m_advertiser` database table (`contractCompanyId`, `agencyId`, `name`, `companyJson`, `note`).

* Because it is in `forms.generated.*`, you shouldn't edit it directly (any changes would be overwritten when code is regenerated).
* Each field in the parent class is annotated with Lombok's `@Getter` and `@Setter`, plus `@ApiModelProperty()`:

---

`AbstractMAdvertiserPostForm` is auto-generated by a custom **Perl code generator** in the `generator/` directory that inspects the live MySQL database schema and renders Template Toolkit (`.tt`) templates.

The Perl generator (generator.pl) actually scaffolds almost the **entire application** across 11 different tasks (configured in generator/config.json).

Here is everything `generator.pl` generates from the MySQL tables:

1: Application Layers (Models, Services, Controllers, Forms)

- `model` (`app/models/generated/Abstract*.java` & `app/models/*.java`): Generates Ebean ORM entity classes with column annotations (`@Id`, `@Column`), getters/setters, and column name constants.

### Web API Unit test

**DbUnit** (`org.dbunit`) is a Java testing library (an extension of JUnit) used to put a database into a known, predictable state before each test runs.

Instead of writing raw `INSERT INTO ...` SQL statements in your Java test code, DbUnit lets you define your test database rows in external files (like CSV, XML, or JSON) and automatically loads them into the database before a test starts.

In this project, DbUnit is used inside `MysqlTestHelper.java`:

Folder of CSVs = Database Tables: When a test calls:

```java
MysqlTestHelper.setUpByCsv("test/data/controllers/MAdvertiserControllerTest/csv");
```

DbUnit looks inside that folder for:

- `table-ordering.txt`: Lists which tables to populate and in what order (important when tables have foreign key constraints).
- `<table_name>.csv` (e.g., `m_advertiser.csv`, `m_agency.csv`): The first line is the column names, and the remaining lines are the rows to insert into MySQL.

`DatabaseOperation.CLEAN_INSERT`: In `MysqlTestHelper.setUpByCsv(...)`, it runs DbUnit's `CLEAN_INSERT` operation:

- `CLEAN`: Deletes any existing rows in the tables listed in `table-ordering.txt`.
- `INSERT`: Inserts the exact rows from the `.csv` files into your local test MySQL database (`hb_test`).

Why it's useful: Every `@Test` method starts with the exact same database rows (e.g. `advertiser_id = 128`, `agency_id = 128`, `login_user_id = 128`), so one test inserting or deleting data never breaks the next test.

---

In Play Framework (Java) testing (`play.test`), `WithApplication` is a JUnit base class that automatically starts and stops a Play `Application` lifecycle around every `@Test` method, while `provideApplication()` is the factory method you override inside that test class to configure which fake/test `Application` gets built.

When your test class extends `WithApplication`:

1. Before each `@Test` runs (`@Before`), JUnit calls your overridden `provideApplication()` method to construct an `Application` instance, starts it (`Helpers.start(app)`), and binds `Http.Context` / Guice dependency injection.
2. Your `@Test` executes with a running Play application context (allowing `route(...)`, `Helpers.fakeRequest()`, database access, or `app.injector().instanceOf(...)` to work).
3. After each `@Test` finishes (`@After`), `WithApplication` automatically shuts down the application (`Helpers.stop(app)`) so tests don't leak state.

---

j

#### Authentication in Unit test

In this application, there are two ways a request can identify which user (`loginUserId`) is making the call:

1. **API Token Headers** (`API-Token-Key` and `API-Token-Secret`) — used when calling from **Swagger UI** or external API clients.
2. **Play Session Cookie** (`session("loginUserId", "128")`) — used when calling from the web browser UI (after logging in) or as a **shortcut in unit tests**.

Both paths go through the exact same two stages during a request:

Stage 1: Authentication Gate (`@Security.Authenticated(LoginAuthenticator.class)`)

Before your controller method even runs, Play calls `LoginAuthenticator` (which extends `AbstractLoginAuthenticator`).

* In Production / Swagger: `LoginAuthenticator` checks for `API-Token-Key` & `API-Token-Secret` in the headers (or `loginUserId` in the session cookie), looks up the `m_api_token` table in MySQL, verifies the user and contract company are active, and checks `m_api_authority` to make sure the user has permission to call that endpoint.
* In Unit Tests: `TestObject.createInjectionMap()` mocks `LoginAuthenticator.getUsername(...)` to always return `"128"`. That way, unit tests don't have to set up `m_api_token` and `m_api_authority` records for every single endpoint just to get past `@Security.Authenticated`.

Stage 2: Identifying the User Inside Services (`BaseModelService.extractMLoginUser()`)

Once inside `MAdvertiserController.createRawTextResponse()`, the controller calls:

1. `validateOnCreate(...)` -> `mAgencyService.findById(agencyId)`
2. `mAgencyService.extractMLoginUser()` (to get the user's `contractCompanyId`)

Both of those call `BaseModelService.extractMLoginUser()`, which checks three places in order:

```java
// 1. First, check if it's an OAuth callback with onetimeTokenKey
if (onetimeTokenKey != null && !onetimeTokenKey.isEmpty()) {
  ...
}
// 2. Otherwise, check if API-Token-Key & API-Token-Secret headers were sent (like in Swagger!)
else if (tokenKey.isPresent() && tokenSecret.isPresent()) {
  MApiToken mApiToken = Ebean.find(MApiToken.class)
      .where()
      .eq("token_key", tokenKey.get())
      .eq("token_secret", tokenSecret.get())
      .findOne();
  if (mApiToken != null) {
    loginUserId = mApiToken.getLoginUserId();
  }
}
// 3. Fallback: check Play's HTTP session for "loginUserId" (used in tests / web session)
else {
  String loginUserIdStr = ctx.session() != null ? ctx.session().get("loginUserId") : null;
  if (loginUserIdStr != null) {
    loginUserId = Long.parseLong(loginUserIdStr);
  }
}

// If none of the 3 provided a loginUserId, throw the exception:
if (loginUserId == null) {
  Logger.warn("loginUserId might be lost.");
  throw new RuntimeException("loginUserId might be lost.");
}
```

---

When you run `testCreateRawTextResponse()`, JUnit executes all `@Before` methods in the inheritance chain from parent class down to child class:

`WithApplication` (Play) → `BaseTestObject` → `TestObject` → `AbstractMAdvertiserControllerTest` → `MAdvertiserControllerTest`

Here is the exact step-by-step setup that runs before `testCreateRawTextResponse()` starts:

step 1 Class Loading (`static` blocks)

* **`BaseTestObject.java` (lines 54–57)**: Sets `config.file` to `conf/test.application.conf` so the test connects to the test database (`hb_test`).
* **`TestObject.java` (lines 20–23)**: Sets the JVM default timezone to the configured default timezone.

step 2 Play Application Startup (`WithApplication.startPlay()`)

Play's `WithApplication` calls `BaseTestObject.provideApplication()` to start a test Play `Application` (`app`) in `Mode.TEST` with custom Guice bindings from `createInjectionMap()`:

- `TestObject.createInjectionMap()` binds two mocked authenticators into Guice:
  - `LoginAuthenticator`: Spied so `getUsername(...)` always returns `"128"`, and `getDisabledColumnStore()` marks `contractCompanyId` and `loginUserId` as disabled columns with default value `"128"`.
  - `DefaultAuthenticator`: Spied so `getUsername(...)` returns `""` and `getDisabledColumnStore()` returns `null`.

step 3 `BaseTestObject.baseBefore()` (`@Before`)

Defined in `BaseTestObject.java` (lines 72–78), this runs four things in order:

1. `this.deleteAllRecordOfMysql()`: Runs `SHOW TABLES;` and executes `TRUNCATE <tableName>;` on **every table** in your local MySQL test database (`hb_test`).
2. **`this.deleteAllRecordOfAwsDynamoDB()`**: Connects to local DynamoDB (`127.0.0.1:8000`), scans all tables, and deletes all items.
3. **`MysqlTestHelper.setUpByCsv("test/data/base/csv")`**: Reads `test/data/base/csv/table-ordering.txt` and uses DbUnit to insert the base records required by almost all endpoints:

   * `m_login_user` (from `m_login_user.csv` — user ID `128`, `contract_company_id = 128`)
   * `m_contract_company` (from `m_contract_company.csv` — company ID `128`, status `AVAILABLE`)

4. `this.customBaseBefore()` (overridden in `AbstractMAdvertiserControllerTest.java` (lines 62–68)):

   * Fetches `MAdvertiserController` and `MAdvertiserService` from `app.injector()`, wraps them in PowerMockito spies via `manageMockBeforeTest(...)` (which also stubs `mAdvertiserService.extractMLoginUser()` to return user `128`), and assigns them to `this.mAdvertiserController` and `this.mAdvertiserService`.
   * Initializes `this.classFieldManager = new ClassFieldManager(MAdvertiser.class)`.

4. `MAdvertiserControllerTest.before()` (`@Before`)

Defined in `MAdvertiserControllerTest.java` (lines 30–37) (this overrides `AbstractMAdvertiserControllerTest.before()`):

1. `MysqlTestHelper.setUpByCsv("test/data/controllers/MAdvertiserControllerTest/csv")`: Reads `test/data/controllers/MAdvertiserControllerTest/csv/table-ordering.txt` and inserts the test-specific rows into MySQL:

   * `m_advertiser` (1 row with `advertiser_id = 128`, `agency_id = 128`, `contract_company_id = 128`)
   * `m_agency` (1 row with `agency_id = 128`, `contract_company_id = 128` — needed so `validateOnCreate()` finds agency `128`)

2. `this.mAdvertiserController.mAgencyService = this.manageMockBeforeTest(app.injector().instanceOf(MAgencyService.class))`: Injects a spied `MAgencyService` into `this.mAdvertiserController` (used when unit tests call controller methods directly, such as `mAdvertiserController.validateOnCreate(...)` in `testValidateOnCreate()`).

## Tiktok

- Tik tok ad has four levels để có thể lấy report data:
  1. `Campaign level`
  2. `Ad group` level: quyết định Quảng cáo sẽ hiển thị ở đâu và cho ai. Một Chiến dịch có thể chứa nhiều Nhóm quảng cáo.
  3. `ad level`
  4. `creative level`: Video, hình ảnh, văn bản quảng cáo (caption), và nút kêu gọi hành động (CTA).
  
- `Creative` là toàn bộ những gì người dùng thực sự nhìn thấy và nghe thấy trên màn hình điện thoại của họ: video, ad text, CTA button, landing page. `Creative` là một "gói" (package) bao gồm tất cả các yếu tố hiển thị với người dùng, chứ không phải chỉ là cái file video riêng lẻ.

- Chế độ Thủ công (Standard Ad) truyền thống: 1 Ad = 1 Creative.
  - Khi bạn tạo một Quảng cáo (Ad), bạn chọn một tổ hợp duy nhất (1 Video + 1 Text + 1 CTA).
  - Nếu bạn muốn thử một Video khác hoặc một dòng Text khác, bạn phải tạo một Ad mới (`Ad ID` mới) nằm trong cùng một `Ad Group`.
  - Như vậy, trong một Ad Group có thể có nhiều Ad, mỗi Ad mang một Creative khác nhau.

- Chế độ Tự động (`Smart Creative`)
  - Khi bật tính năng Smart Creative, bạn không tạo từng Ad riêng lẻ. Thay vào đó, bạn tải lên "nguyên liệu" (Assets): Tải lên 5 Video khác nhau, viết 5 dòng Text khác nhau, chọn vài nút CTA.
  - Hệ thống TikTok sẽ tự động kết hợp ngẫu nhiên các thành phần này để tạo ra hàng chục biến thể Creative khác nhau (Ví dụ: Video 1 + Text 3, Video 2 + Text 1...).
  - Tất cả các biến thể này thường nằm chung dưới 1 Ad ID duy nhất của chiến dịch thông minh. Hệ thống sẽ tự tìm ra "tổ hợp thắng cuộc" (Winning Combination) để phân phối nhiều nhất. => In this case, one ad id has many creative id.

- Cấp độ `Ad Group`: Chắc chắn có nhiều Creative (thông qua việc tạo nhiều Ad).
- Cấp độ `Ad`: Chỉ có nhiều Creative nếu dùng tính năng Smart Creative/ACO.

`Upgraded Smart+`: một campaign

An `ad` is the smallest advertising unit and is the content presented to the target audience.

- `app_id`: An Application identifier used when making API calls. To get app_id, follow the instructions in Get Started - Create a developer app.
- `secret`: Each application has a unique secret key. The `app_id` and `secret` are obtained together when your application has been approved.

campaign type: Upgraded Smar+, Manual, Smart+

### Async Report

API Referenre > Ads, Reporting

With synchronous mode, you make an API request and the data will be returned in the response almost instantly. In `asynchronous mode`, you make an API request to create a task for getting the data. You need to wait some time for the task to complete. When the task is completed, you make another API request to download the data.

2 queue tạo task có cùng advertiser id, request param (metric, dimension) thì sẽ trả task id giống nhau kể cả khi dùng 2 oauth access token khác nhau

- `TiktokReportService.generateUntranslatedReportHeader()`
  - has more fields than `REPORT_TYPE.getQueryMetricList()`. The fields are: ADVERTISER_ID, AD_ID, STAT_TIME_DAY, GENDER, AD_ID_V2 => đây là những field dimension
  - match exactly with `REPORT_TYPE.getCsvColumnList()` except that `getCsvColumnList()` use `getResponseMetric()` while `generateUntranslatedReportHeader()` uses `getQueryMetric()`)

`getCsvColumnList()` dùng `getResponseMetric()` vì nó được dùng trong writer viết ra dòng đầu tiên (header) cho file csv xuất lên S3 cho phía khách hàng.

`csvColumnPositionMap` chứa field trong header xuất ra s3, key là position trong header của csv tải về từ API

---

tiktok có 3 loại, chỉ có loại upgraded nó trả về cả 2 level

upgraded smart plus

chỉ định ad id v2 thì api chỉ trả về ad level
chỉ định ad id thì api trả về cả 2 level ad & creative

- Different report types support different dimensions.
- 3501, 3504: report type basic
- 3502, 3503, 05, 06: report type audience

You can retrieve the creative level data for Upgraded Smart+ Ads when report_type is BASIC, AUDIENCE

<https://business-api.tiktok.com/portal/docs/report-types/v1.3>

### Task Check field định kỳ

Trường hợp có thay đổi: <https://ever-rise.backlog.jp/view/ER100FUJIYAMA-7764>

Requests gởi tới API của tiktok để tạo task download report:

```json
{code}
=============  3501 =============
POST /open_api/v1.3/report/task/create/?data_level=AUCTION_AD&dimensions=["stat_time_day", "ad_id_v2"]&start_date=2026-06-24&end_date=2026-06-24&output_format=CSV_DOWNLOAD&advertiser_id=7126757427202080769&report_type=BASIC HTTP/1.1
Host: business-api.tiktok.com
Access-Token: dfa540f
Content-Type: application/json
Content-Length: 1918
{
"metrics": ["campaign_id","campaign_name","adgroup_id","adgroup_name","ad_name","spend","cpc","cpm","impressions","clicks","ctr","reach","cost_per_1000_reached","frequency","conversion","cost_per_conversion","conversion_rate","real_time_conversion","real_time_cost_per_conversion","real_time_conversion_rate","video_play_actions","video_watched_2s","video_watched_6s","video_views_p100","video_views_p75","video_views_p50","video_views_p25","average_video_play","average_video_play_per_user","follows","likes","comments","shares","profile_visits","profile_visits_rate","clicks_on_music_disc","real_time_app_install","app_install","registration","purchase","app_event_add_to_cart","checkout","view_content","next_day_open","add_payment_info","add_to_wishlist","launch_app","complete_tutorial","create_group","join_group","create_gamerole","spend_credits","achieve_level","unlock_achievement","sales_lead","in_app_ad_click","in_app_ad_impr","loan_apply","loan_credit","loan_disbursement","login","ratings","search","start_trial","subscribe","vta_conversion","cost_per_vta_app_install","vta_app_install","vta_registration","cost_per_vta_registration","vta_purchase","cost_per_vta_purchase","cta_conversion","cost_per_cta_app_install","cta_app_install","cta_registration","cost_per_cta_registration","cta_purchase","cost_per_cta_purchase","complete_payment_roas","complete_payment","page_browse_view","button_click","online_consult","user_registration","product_details_page_browse","web_event_add_to_cart","on_web_order","initiate_checkout","add_billing","page_event_search","form","download_start","on_web_add_to_wishlist","on_web_subscribe","onsite_shopping_roas","onsite_shopping","onsite_initiate_checkout_count","onsite_on_web_detail","onsite_add_to_wishlist","onsite_add_billing","onsite_on_web_cart","onsite_form","onsite_download_start","ix_page_view_count","ix_button_click_count","ix_product_click_count"]
}

=============  3502 =============
POST /open_api/v1.3/report/task/create/?data_level=AUCTION_AD&dimensions=["stat_time_day", "ad_id_v2", "gender", "age"]&start_date=2026-06-24&end_date=2026-06-24&output_format=CSV_DOWNLOAD&advertiser_id=7126757427202080769&report_type=AUDIENCE HTTP/1.1
Host: business-api.tiktok.com
Access-Token: dfa540f1
Content-Type: application/json
Content-Length: 271
{
"metrics": ["campaign_id","campaign_name","adgroup_id","adgroup_name","ad_name","spend","cpc","cpm","impressions","clicks","ctr","conversion","cost_per_conversion","conversion_rate","real_time_conversion","real_time_cost_per_conversion","real_time_conversion_rate"]
}

=============  3503 =============
POST /open_api/v1.3/report/task/create/?data_level=AUCTION_AD&dimensions=["stat_time_day", "ad_id_v2", "platform"]&start_date=2026-06-24&end_date=2026-06-24&output_format=CSV_DOWNLOAD&advertiser_id=7126757427202080769&report_type=AUDIENCE HTTP/1.1
Host: business-api.tiktok.com
Access-Token: dfa540f1370
Content-Type: application/json
Content-Length: 271
{
"metrics": ["campaign_id","campaign_name","adgroup_id","adgroup_name","ad_name","spend","cpc","cpm","impressions","clicks","ctr","conversion","cost_per_conversion","conversion_rate","real_time_conversion","real_time_cost_per_conversion","real_time_conversion_rate"]
}
```

### Tiktok Terms

- tiktok có 3 loại: manual, smart plus, upgraded smart plus
  - manual có 3 level: campaign, ad group, ad
  - smart plus & upgraded smart plus cũng có 3 level tương tự

---

Sub-Platforms

`TikTok for Business` is a global platform that provides products and solutions to help brands of all sizes drive business impact. Don't confuse with `Tiktok API for Business Developer`.

`TikTok Business Center` is a one-stop business hub that enables organizations to centralize assets management, permission allocation, also allows advertisers to manage multiple TikTok ad accounts among multiple users in a safe, efficient way.

- `tiktok for business developer` (`business-api.tiktok.com`, the Developer Engine):
  - What it is: The technical entry point (API) for software engineers and systems.
  - The Goal: Automating tasks programmatically by writing code to talk directly to TikTok’s servers.

- `ads.tiktok.com` (The Visual UI, `TikTok Ads Manager`)
  - It is the user interface designed for browser use.
  - The Goal: Creating and tracking ad campaigns manually by clicking buttons, uploading media via forms, and reading visual charts.
  - TikTok Ads Manager is an ad platform where advertisers can create and manage TikTok ad campaigns and ad creatives, view and analyze ad performance reports.
  - Ngoài ra, tiktok còn có các UI khác như: TikTok Business Center (`business.tiktok.com`), TikTok Shop Seller Center (`seller.tiktok.com`)

Almost everything you do with the `TikTok API for Business Developer` can be done manually using TikTok's Graphical User Interfaces (GUIs).  
The TikTok API for Business isn't a separate, secret advertising system. Instead, it is just a "programmatic bridge" that allows developers to write code to click buttons, upload files, and pull reports automatically rather than doing it by hand inside TikTok's web dashboards.

- TikTok API for Business is separated into the following APIs:
  - Marketing API: Interact with `TikTok Ads Manager` functionality at scale, allowing developers to programmatically query data, create and manage ads, and perform a wide variety of other tasks.

---

## Twitter

asynchronous report tạo `job`

The `synchronous` endpoint supports **short time ranges** and is ideal for real-time campaign optimizations. The asynchronous endpoints support much longer time ranges and are, thus, intended for fetching much more data, ideal for generating reporting or historical backfills.

- `User Account` (identified by `user_id` & `@username`)
  - This is a regular X account user for posting, normal usage. One or more X users can have access to an Ads Account.
  - To create an Ads Account, you use your regular X User Account. User account own ads_account
  - One X user can manage multiple `ads_accounts`.
  - The `OAuth Access Token` belongs to a specific `@username` (the X user who authorized the app). That token can access an `ads_account` if that `@username` has permission on the Ads Account.

- `Ads Account` (identified by `account_id` e.g. `18ce54d4x5t`)
  - This is the top-level advertising account. It holds campaigns, line items, funding instruments, creatives, audiences, etc. Most API endpoints use `:account_id` in the URL (e.g., `/stats/accounts/:account_id`).
  - An Ads Account can only be created by one X user account (your `@username`). That creator becomes the initial `Account Administrator`.
  - However, after creation, the Ads Account is not limited to just that one user. The owner (or any Account Administrator) can grant access to multiple other X user accounts (`@usernames`) with different permission level (e.g., Account Administrator, Ad Manager, Campaign Analyst, etc.) => One `ads_account` can be managed by multiple `@username`

- `Developer account` (identified by the same `user_id` & `@username`)
  - Your account on the X Developer Platform
  - Only used to create Apps & get API keys (Consumer Key etc.)
  - You need a regular X account to create a Developer Account.

- `User token level Rate Limits`: for OAuth access token; One token accessing many accounts shares quota
  - One token = one set of user-level quotas.
  - This is the default/fallback limit.
  - One token can have access to one or more `ad_accounts` because one `@username` can have access to multiple Ads Accounts.
  - An `OAuth User Access Token` is Granted by the User Account (`@username`) To the Developer App
  - The token can only access Ads Accounts that your `@username` has permission to.
- `ads_account level Rate Limits`
  - A subset of endpoints are enabled to use ad account level rate limiting.

Developers should utilize the `ad_account level rate limit` when it is returned in response headers and only utilize user level limit when the ad account limit is NOT found.

- In the X Ads API, `entity` refers to the type of object you want to fetch data for (especially in analytics/stats endpoints). An entity is any object in the Ads hierarchy that can have performance metrics associated with it.
- `Ads Account`: Top-level container,Your business account
- `Campaign`: High-level goal + overall budget
- `Line Item` (Ad Group): Targeting + Bidding + Budget
  - You can have many Line Items inside one Campaign (different targeting, bids, creatives).
  - X recommends pulling stats (metrics) at the Line Item level (`entity=LINE_ITEM`) because it's the most granular and useful level.
- `Promoted Tweet`: The actual ad creative,Specific Tweet being promoted
- `PROMOTED_ACCOUNT`

- Yes, an active entity (e.g. a Line Item, Promoted Tweet, Campaign, etc.) can have multiple placements.
- Khi get active entities nó return placement, khi tạo job lấy metric thì mình add parameter placement mình muốn

- `&placement=ALL` => returns impressions for this entity from ALL placements
- `&placement=ALL_ON_TWITTER` => returns only impressions from inside X

- For most analytics/stats endpoints → You can request up to 20 entity_ids per request.
- `PROMOTED_TWEET` is one of the most commonly batched entities.
- Instead of requesting 100 Promoted Tweets in one call (which would fail), you process them in groups of 20.
- Example: If you have 87 Promoted Tweets, you will make 5 jobs (4 jobs of 20 + 1 job of 7).

---

```json
{
      "data_type": "stats",
      "time_series_length": 24,
      "data": [
        {
          "id": "dvcz7",
          "id_data": [
            {
              "segment": null,
              "metrics": {
                "impressions": [
                  0,0,2792,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
                ],
                "engagements": [
                  0,0,60,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
                ],
                "video_total_views": [
                  0,0,1326,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
                ]
              }
            }
          ]
        }
      ],
      "request": {}
    }
```

The length of the array depends on the `granularity` you requested and the time range (`start_time` to `end_time`).

- The first number in the array = the first hour after your `start_time`.
- Each next number = the next hour.

Example (if you requested `start_time=2026-03-05T00:00:00Z` and `granularity=HOUR`):

- Index 0 → 2026-03-05 00:00 ~ 01:00 → 0 impressions
- Index 1 → 2026-03-05 01:00 ~ 02:00 → 0 impressions
- Index 2 → 2026-03-05 02:00 ~ 03:00 → 2792 impressions
- ... and so on.

- If you want daily totals → use `granularity=DAY`
- If you want overall total → use `granularity=TOTAL` (returns a single number instead of array)
- You can sum the array yourself to get the total: 2792 in this case.

## Other Platforms

logicad

In the case of Logicad, each queue is executed 100% sequentially. Không tạo thread mới. Chỉ có một thread.

- Queue 1 starts downloading (download()).
- The thread waits until Queue 1 completely finishes (or encounters an error and returns).
- Only then does the loop move to Queue 2 in the for loop.

## Advertising Terms

- CPC (Cost Per Click) - Tính tiền theo Lượt Nhấp: chỉ khi nào người dùng click vào link dẫn đến website/app của bạn thì bạn mới bị trừ tiền.
- CPM (Cost Per Mille) - Tính tiền theo Lượt Hiển Thị: cứ quảng cáo đập vào mắt 1,000 người (không cần biết họ có click hay không), bạn sẽ phải trả một khoản tiền cố định.
- CPA / oCPM (Cost Per Action / Conversion) - Tính tiền theo Lượt Chuyển Đổi: Bạn đặt mục tiêu là: "Tôi chỉ muốn trả tiền khi có người Mua hàng hoặc Tải app thành công".

---

UTM Parameters

Marketers use TML to figure out: "Where did my user come from?", how did people found out about their website?

The marketing team of the company adds utm params to the links leading to their website.

- brand name of the traffic source: youtube, twitter, tiktok, facebook, instagram, etc
- medium (traffic type):
  - organic traffic: coming from a search engine (`google/organic`, `bing/organic`)
  - referral: coming from another website (`facebook/referral`)
  - none: "I'm not sure how they got here" (`(direct)/(none`))
  - `cpc` or `ppc`
- Campaign (purpose of the traffic)

