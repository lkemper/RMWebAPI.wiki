# Welcome to the RMWebAPI wiki!
1. [[Page 1|https://github.com/lkemper/RMWebAPI/wiki/Page-1]]
1. Page 2

* Item 1
* Item 2


         public MailMessage BuildEmail(AlertDetails alertDetail)
        {
            var mail = new MailMessage();

            mail.From = new MailAddress(this._config.AppSettings["AlertEmailFrom"]);
            mail.To.Add(this._config.AppSettings["AlertEmailTo"]);
            mail.Subject = this._config.AppSettings["AlertEmailSubject"];
            mail.Body = string.Format(@"{0}</br></br><b>Audit Table Session Id:</b> {1}</br>", alertDetail.AlertText, alertDetail.AlertSessionId);
            mail.IsBodyHtml = true;

            return mail;
        }



