@Profile allows you to control which components or configurations are loaded based on the environment or configuration profile, providing flexibility and customization in your Spring Boot applications


public interface NotificationService {
    void sendNotification(String message);
}

@Component
@Profile("dev")
public class EmailNotificationService implements NotificationService {
    @Override
    public void sendNotification(String message) {
        System.out.println("Sending email notification in development environment: " + message);
    }
}

@Component
@Profile("prod")
public class SMSNotificationService implements NotificationService {
    @Override
    public void sendNotification(String message) {
        System.out.println("Sending SMS notification in production environment: " + message);
    }
}
------------------------------------------------------------------------------
spring.profiles.active=dev

--------------------------------------------------------------------------------------

@Service
public class NotificationManager {

    private final NotificationService notificationService;

    // Inject the notification service based on active profile
    public NotificationManager(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void sendNotification(String message) {
        notificationService.sendNotification(message);
    }
}


