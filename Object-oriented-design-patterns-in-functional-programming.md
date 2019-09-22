Examples from Wikipedia

# Abstract factory

Java
```java
interface Button {
  void Point();
}

class WaterButton implements Button {
  @Override
  public void paint() { /* ... */ }
}

class ParkButton implements Button {
  @Override
  public void paint() { /* ... */ }
}

interface GUIFactory {
  public Button createButton();
}

class WaterFactory implements GUIFactory {
  @Override
  public Button createButton() { return new WaterButton(); }
}

class ParkFactory implements GUIFactory {
  @Override
  public Button createButton() { return new ParkButton(); }
}
// main
class Example {
  private static GUIFactory factory(String choice) {
    switch (appearance) {
      case "water":
        return new WaterFactory();
      case "park":
        return new ParkFactory();
    }
  }
  
  public static void main(String[] arguments) {
    var random = List.of("water", "park").get(new Random().nextInt(2));
    var factory = factory(random);
    var button = factory.createButton();
    button.paint();
  }
}
```
TypeScript (functional)
```typescript
type Choice = "water" | "park";

interface Button {
  paint: () => void;
}

interface GUIFactory {
  createButton: () => Button;
}

function getFactory(Choice choice): GUIFactory {
  switch (choice) {
    case "water":
      return {
        createButton: () => {
          paint: () => { console.log("water"); }
        }
      };
    case "park":
      return {
        createButton: () => {
          paint: () => { console.log("park"); }
        }
      };
  }
}

// main
const choice: Choice = ["water", "park"][Math.round(Math.random())];
const factory = getFactory(choice);
const button = factory.createButton();
button.paint();
```

# Builder

Java
```java
class Car {
  int wheel;
  String color;
  
  public Car(int wheel, String color) {
    this.wheel = wheel;
    this.color = color;
  }

  public String spec() {
    return "Wheels: " + wheel + ", color: " + color;
  }
}

class CarBuilder {
  int wheel;
  String color;

  public CarBuilder setWheel(int wheel) {
    this.wheel = wheel;
    return this;
  }

  public CarBuilder setColor(String color) {
      this.color = color;
      return this;
  }

  public Car getCar() {
    return new Car(wheel, color);
  }
}

// main
class Example {
  public static void main(String[] arguments) {
    var car = new CarBuilder().setWheel(4).setColor("Black").getCar();
    System.out.print(c);
  }
}
```
TypeScript (functional)
```typescript
interface Car {
  wheel: number;
  color: string;
  spec: () => string;
}

interface CarConfiguration {
  wheel: number;
  color: string;
}

function makeCar({wheel, color}: CarConfiguration): Car {
  return {
    wheel,
    color,
    spec() {
      return `Wheels: ${wheels}, color: ${color}`;
    }
  };
}

// main
const car = makeCar({wheel: 4, color: "Black"});
console.log(car.spec());
```

# Factory method

Java
```java
public abstract class Room {
  abstract void connect(Room room);
}

public class MagicRoom extends Room {
  public void connect(Room room) { /* ... */ }
}

public class OrdinaryRoom extends Room {
  public void connect(Room room) { /* ... */ }
}

public abstract class MazeGame {
  final List<Room> rooms = new ArrayList<>();

  public MazeGame() {
    var room1 = makeRoom();
    var room2 = makeRoom();
    room1.connect(room2);
    rooms.add(room1);
    rooms.add(room2);
  }

  abstract protected Room makeRoom();
}

public class MagicMazeGame extends MazeGame {
  @Override
  protected Room makeRoom() {
    return new MagicRoom();
  }
}

public class OrdinaryMazeGame extends MazeGame {
  @Override
  protected Room makeRoom() {
    return new OrdinaryRoom();
  }
}

// main
class Example {
  public static void main(String[] arguments) {
    var ordinaryGame = new OrdinaryMazeGame();
    var magicGame = new MagicMazeGame();
  }
}
```
TypeScript (functional)
```typescript
interface Room {
  connect: (Room) => void;
}

interface MazeGame {
  rooms: Room[];
}

function makeMagicRoom(): Room {
  return { connect: () => { /* ... */ } };
}

function makeOrdinaryRoom(): Room {
  return { connect: () => { /* ... */ } };
}

function makeMazeGame(roomMaker: () => Room): MazeGame {
  const room1 = roomMaker();
  const room2 = roomMaker();
  return {
    rooms: [room1, room2]
  };
}

// main
const ordinaryGame = makeMazeGame(makeOrdinaryRoom);
const magicGame = makeMazeGame(makeMagicRoom);
```

# Prototype

Java
```Java
public class Prototype implements Cloneable {
  public Prototype clone() throws CloneNotSupportedException {
    return (Prototype) super.clone();
  }
}

// main
class Example {
  public static void main(String[] arguments) {
    var original = new Prototype();
    var clone = original.clone();
  }
}
```
TypeScript (functional)
```typescript
// main
const original = {};
const clone = {...original};
```

# Singleton

Java
```java
public final class Waterpark {
  private static final Waterpark INSTANCE = new Waterpark();

  private Singleton() { }

  public void water() { }
  public void park() { }

  public static Waterpark getInstance() { return Waterpark; }
}

// main
class Example {
  public static void main(String[] arguments) {
    var waterpark = Waterpark.getInstance();
    waterpark.water();
    waterpark.park();
  }
}
```
TypeScript (functional)
```typescript
const waterpark = {
  water() { }
  park() { }
};

// main
waterpark.water();
waterpark.park();
```

# Adapter

Java
```java
interface LightningPhone {
  void recharge();
  void useLightning();
}

interface MicroUSBPhone {
  void recharge();
  void useMicroUSB();
}

class IPhone implements LightningPhone {
  private boolean connector;

  @Override
  public void useLightning() {
    connector = true;
    System.out.println("Lightning connected");
  }

  @Override
  public void recharge() {
    if (connector) {
      System.out.println("Recharge started");
      System.out.println("Recharge finished");
    } else {
      System.out.println("Connect lightning first");
    }
  }
}

class Android implements MicroUSBPhone {
  private boolean connector;

  @Override
  public void useMicroUSB() {
    connector = true;
    System.out.println("Micro USB connected");
  }

  @Override
  public void recharge() {
    if (connector) {
      System.out.println("Recharge started");
      System.out.println("Recharge finished");
    } else {
      System.out.println("Connect MicroUSB first");
    }
  }
}

class LightningtoMicroUSBAdapter implements MicroUSBPhone {
  private final LightningPhone lightningPhone;

  public LightningToMicroUSBAdapter(LightningPhone phone) {
    lightningPhone = phone;
  }

  @Override
  public void useMicroUSB() {
    System.out.println("Micro USB connected");
    lightningPhone.useLightning();
  }

  @Override
  public void recharge() {
    lightningPhone.recharge();
  }
}

// main
public class Example {
  static void rechargeMicroUSBPhone(MicroUSBPhone phone) {
    phone.useMicroUSB();
    phone.recharge();
  }

  static void rechargeLightningPhone(LightningPhone phone) {
    phone.useLightning();
    phone.recharge();
  }

  public static void main(String[] arguments) {
    var android = new Android();
    var iPhone = new IPhone();

    System.out.println("Recharge Android with Micro USB");
    rechargeMicroUSBPhone(android);
    System.out.println("Recharge iPhone with Lightning");
    rechargeLightningPhone(iPhone);

    System.out.println("Recharging iPhone with Micro USB");
    rechargeMicroUSBPhone(new LightningToMicroUSBAdapter(iPhone));
  }
}
```
TypeScript (functional)
```typescript
interface LightningPhone {
  recharge: () => void;
  useLightning: () => void;
}

interface MicroUSBPhone {
  recharge: () => void;
  useMicroUSB: () => void;
}

function create_iPhone(): LightningPhone {
  return {
    connector: false,
    recharge() {
      if (this.connector) {
        console.log("Recharge started");
        console.log("Recharge finished");
      } else {
        console.log("Connect lightning first");
      }
    },
    useLightning() {
      this.connector = true;
      console.log("Lightning connected");
    }
  };
}

function createAndroid(): MicroUSBPhone {
  return {
    connector: false,
    recharge() {
      if (this.connector) {
        console.log("Recharge started");
        console.log("Recharge finished");
      } else {
        console.log("Connect micro USB first");
      }
    },
    useMicroUSB() {
      this.connector = true;
      console.log("Micro USB connected");
    }
  };
}

function adaptToMicroUSB(iPhone: LightningPhone): MicroUSBPhone {
  return {
    useMicroUSB() {
      iPhone.useLightning();
      console.log("Micro USB connected");
    },
    recharge() {
      iPhone.recharge();
    }
  };
}

function chargeLightning(phone: LightningPhone) {
  phone.useLightning();
  phone.recharge();
}

function chargeMicroUSB(phone: MicroUSBPhone) {
  phone.useMicroUSB();
  phone.recharge();
}

// main
const iPhone = create_iPhone();
chargeLightning(iPhone);
const android = createAndroid();
chargeMicroUSB(android);
chargeMicroUSB(adaptToMicroUSB(iPhone));
```