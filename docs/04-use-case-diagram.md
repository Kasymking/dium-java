# Use-case diagram

A student can be both a customer and a courier, but cannot deliver their own order.

```mermaid
flowchart LR
    student["👤 Student"]
    owner["👤 Venue owner"]
    admin["👤 Administrator"]

    subgraph DIUM
        direction TB
        subgraph ordering [Ordering]
            browse(["Browse venues<br>and menus"])
            place(["Place<br>an order"])
            pay(["Pay by Kaspi<br>or points"])
            track(["Track<br>an order"])
        end
        subgraph delivery [Delivery]
            take(["Take<br>a delivery"])
            complete(["Complete delivery<br>with a code"])
            report(["Report<br>a problem"])
            handover(["Hand order<br>to courier"])
        end
        subgraph venue [Venue]
            menu(["Manage<br>the menu"])
            process(["Accept, reject or<br>update an order"])
        end
        subgraph administration [Administration]
            register(["Register a<br>venue owner"])
            resolve(["Resolve delivery<br>problems"])
            points(["Adjust<br>points"])
        end
    end

    student --- browse
    student --- place
    student --- track
    student --- take
    student --- complete
    student --- report
    owner --- report
    owner --- handover
    owner --- menu
    owner --- process
    admin --- register
    admin --- resolve
    admin --- points
    place -. "include" .-> pay
```

Everything except browsing requires logging in.

## Main use case: place an order

| | |
|---|---|
| **Actor** | Student |
| **Before** | The student is logged in and the venue is open |
| **Main flow** | 1. The student adds dishes to the cart.<br>2. The student chooses pickup or delivery.<br>3. The student chooses Kaspi or points and confirms.<br>4. The system creates the order and notifies the venue in WhatsApp.<br>5. The venue accepts the order and prepares it.<br>6. The student collects the order or receives it from a courier. |
| **If something goes wrong** | • The venue is closed, or there are not enough points: the order is not created.<br>• The venue does not answer within 5 minutes: the order is cancelled.<br>• The order is cancelled after payment with points: the points are returned. |
| **After** | The order is completed or cancelled |
