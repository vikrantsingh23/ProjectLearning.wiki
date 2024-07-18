@Schedules Annotation
The @Schedules annotation is used to specify multiple @Scheduled annotations on the same method. It allows you to define multiple scheduling configurations for a single method, each with its own fixed rate or cron expression.

Example:
java
Copy code
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;
import org.springframework.scheduling.annotation.Schedules;

@Component
public class ScheduledTasks {

    // Multiple schedules for the same method
    @Schedules({
        @Scheduled(fixedRate = 5000),
        @Scheduled(cron = "0 0 10 * * ?")
    })
    public void task() {
        System.out.println("Task: Executed at every 5 seconds and at 10:00 AM every day");
    }
}
In this example:

@Schedules is used to combine two different scheduling configurations (fixedRate and cron) for the task() method.
This allows task() to be executed both every 5 seconds (fixedRate = 5000) and at 10:00 AM every day (cron = "0 0 10 * * ?").
Key Differences:
@Scheduled: Applies a single scheduling configuration to a method.
@Schedules: Allows for specifying multiple @Scheduled annotations within a single @Schedules annotation, providing flexibility to define different scheduling behaviors for the same method.
Use Cases:
@Scheduled: Use when a method needs a single scheduling configuration, such as periodic tasks or cron-based jobs.
@Schedules: Use when a method requires multiple scheduling configurations, allowing it to execute at different intervals or times based on different criteria.