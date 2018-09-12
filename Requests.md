# Requests
## ActionBuilder
See `https://core.telegram.org/bots/api#<METHOD_NAME>` to get information about method's

#### Example:
```
@RestController
public class Sender {

    private final ActionBuilder actionBuilder;

    public Sender(ActionBuilder actionBuilder) {
        this.actionBuilder = actionBuilder;
    }

    @RequestMapping("/send")
    public Message greeting(@RequestParam(value = "msg") String msg, @RequestParam(value = "id") long chatId) {
        // send message with msg as text to chat with id = chatId
        return actionBuilder.sendMessage()
                .setChatId(chatId)
                .setText(msg)
                .send()
                .orElse(new Message());
    }

}
```
## TelegramProcessor
Interface allowed setup webhook receiver. 

#### Example:
```

@RestController
public class TelegramWebhookReceiver {

    private final TelegramProcessor processor;

    public TelegramWebhookReceiver(TelegramProcessor processor) {
        this.processor = processor;
    }

    @RequestMapping(path="/receive")
    public String receiver(Update update){
        processor.receive(update);
        return "OK";
    }

}

```
## TelegramUpdater
Interface allowed load new updates from server

#### Example:
```
@Service
public class UpdaterSchedule {
    private static final long REQUEST_DELAY = 1_500L;
    private final TelegramUpdater updater;

    public UpdaterSchedule(TelegramUpdater updater) {
        this.updater = updater;
    }


    @Scheduled(fixedDelay = REQUEST_DELAY)
    public void upd() {
        updater.longPolling();
    }
}

```
## UpdateErrorListener
Allowed to hook error that throws by when `TelegramUpdate#longPolling()` runned

#### Example:
```
@Component
public class ErrorListener implements UpdateErrorListener {
    private static final Logger LOGGER = LoggerFactory.getLogger(ErrorListener.class);

    public void onError(Update update, Exception onProcessException) {
        LOGGER.error("", onProcessException);
    }
}

```
