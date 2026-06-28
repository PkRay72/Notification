# Notification. 

abstract class Notification
{
    String recipient;
    String message;

    Notification(String recipient, String message)
    {
        this.recipient = recipient;
        this.message = message;
    }

    abstract void sendNotification();

    void display()
    {
        System.out.println("Recipient: " + recipient);
        System.out.println("Message: " + message);
    }
}

// EmailNotification
class EmailNotification extends Notification
{
    String subject;

    EmailNotification(String recipient, String message, String subject)
    {
        super(recipient, message);
        this.subject = subject;
    }

    void sendNotification()
    {
        System.out.println("Sending EMAIL to " + recipient);
        System.out.println("Subject: " + subject);
        System.out.println("Message: " + message);
    }
}

// SMSNotification
class SMSNotification extends Notification
{
    String mobileNumber;

    SMSNotification(String recipient, String message, String mobileNumber)
    {
        super(recipient, message);
        this.mobileNumber = mobileNumber;
    }

    void sendNotification()
    {
        System.out.println("Sending SMS to " + mobileNumber);
        System.out.println("Message: " + message);
    }
}

// PushNotification
class PushNotification extends Notification
{
    String deviceId;

    PushNotification(String recipient, String message, String deviceId)
    {
        super(recipient, message);
        this.deviceId = deviceId;
    }

    void sendNotification()
    {
        System.out.println("Sending PUSH notification to device " + deviceId);
        System.out.println("Message: " + message);
    }
}

// Main class
class Main
{
    public static void main(String[] args)
    {
        Notification[] n = new Notification[3];

        n[0] = new EmailNotification("Rahul", "Meeting at 5 PM", "Office Meeting");
        n[1] = new SMSNotification("Aman", "Your OTP is 4567", "9876543210");
        n[2] = new PushNotification("Priya", "New update available", "Device123");

        for(int i = 0; i < n.length; i++)
        {
            n[i].sendNotification();
            System.out.println("-------------------");
        }
    }
}
