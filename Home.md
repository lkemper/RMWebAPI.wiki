# Welcome to the RMWebAPI wiki!

Go to [[Page 1|https://github.com/lkemper/RMWebAPI/wiki/Page-1]] for more information about something very interesting.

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



