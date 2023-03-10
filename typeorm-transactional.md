## 들어가기 앞서

현재 저희 프로젝트에서는 `typeorm-transactional`를 통해 Transaction을 관리하고 있습니다.

해당 문서에서는 `typeorm-transactional`를 사용한 이유와 사용 방법에 대해 정리합니다.

## 구조 고민

현재 저희 프로젝트에선 Nest.js를 통해 백앤드 개발을 진행중입니다. 이에 MVC 구조를 통해 프로젝트를 관리하고 있습니다.

해당 구조는 다음과 같습니다.

![Frame 5](https://user-images.githubusercontent.com/60173534/224229843-1ea2bec0-c2b5-4e08-b1f0-995bc0e6ed40.png)

해당 구조를 사용하기 위해 CustomRepository 선언했습니다. 코드는 다음과 같습니다. 

```ts
import { Inject } from '@nestjs/common';
import { EntityTarget, Repository } from 'typeorm';

import { TransactionManager } from '@/common/transaction.manager';

export abstract class RootRepository<T> extends Repository<T> {
  constructor(
    @Inject(TransactionManager) private readonly txManager: TransactionManager,
  ) {
    super(RootRepository, txManager.getEntityManager());
  }

  abstract getName(): EntityTarget<T>;

  protected getRepo(): Repository<T> {
    return this.txManager.getEntityManager().getRepository(this.getName());
  }
}
```

TypeORM 0.3.0 부터 EntityRepository가 deprecated되었기 때문에 직접 RootRepositoy란 Customic한 class 개발하여 진행하였습니다.

해당 코드를 개발하며 진행한 예상 플로우는 다음과 같습니다.

1. **AppModule에 등록한 `TransactionMiddleware`을 통해 Nest.js에서 제공하는 namespace에 EntityManager를 등록**
2. **Service에서 `Transactional` decorator를 통해 namespace에 등록된 EntityManager를 가져와 Repository에 주입**
3. **Repository에서 주입된 EntityManager를 통해 transaction 및 original Function 실행**

해당 플로우를 예상하며 `TransactionMiddleware`와 `Transactional` decorator를 생성했습니다.

```ts
// transaction.middleware.ts
@Injectable()
export class TransactionMiddleware implements NestMiddleware {
  constructor(private readonly em: EntityManager) {}
  use(_req: Request, _res: Response, next: NextFunction) {
    const namespace =
      getNamespace(PLANDAR_NAMESPACE) ?? createNamespace(PLANDAR_NAMESPACE);
    return namespace.runAndReturn(async () => {
      Promise.resolve()
        .then(() => this.setEntityManager())
        .then(next);
    });
  }

  private setEntityManager() {
    const namespace = getNamespace(PLANDAR_NAMESPACE) as Namespace;
    namespace.set<EntityManager>(PLANDAR_ENTITY_MANAGER, this.em);
  }
}
...

// app.module.ts

...

export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(TransactionMiddleware).forRoutes('*');
  }
}
```

생성한 `TransactionMiddleware`를 AppModule에 등록하여 route요청이 들어올때마다 실행되도록 작성했습니다.

<br />

```ts
// transaction.decorator.ts
export function Transactional() {
  return function (
    _target: object,
    _propertyKey: string | symbol,
    descriptor: TypedPropertyDescriptor<any>,
  ) {
    const originMethod = descriptor.value;

    async function transactionWrapped(...args: unknown[]) {
      const nameSpace = getNamespace(PLANDAR_NAMESPACE);
      if (!nameSpace || !nameSpace.active)
        throw new InternalServerErrorException(
          `${PLANDAR_NAMESPACE} is not active`,
        );

      const em = nameSpace.get(PLANDAR_ENTITY_MANAGER) as EntityManager;
      if (!em)
        throw new InternalServerErrorException(
          `Could not find EntityManager in ${PLANDAR_NAMESPACE} nameSpace`,
        );

      return await em.transaction(async (tx: EntityManager) => {
        nameSpace.set<EntityManager>(PLANDAR_ENTITY_MANAGER, tx);
        return await originMethod.apply(this, args);
      });
    }

    descriptor.value = transactionWrapped;
  };
}

// user.service.ts

@Injectable()
export class UserService {
  constructor(
    private readonly userRepo: UserRepository,

  ) {}

  ...

  @Transactional()
  async getUsers() {
    return this.userRepo.find();
  }

  ...

}
```

`@Transactional()`를 통해 등록된 `EntityManager`를 가져와 Transaction을 실행하여 하나에 Transaction내부에서 Service 함수들이 실행될 수 있도록 작성했습니다.


### 에러 발생

해당 코드를 실행하고 요청을 보내니 에러가 발생하였습니다.

<img width="807" alt="image" src="https://user-images.githubusercontent.com/60173534/224245732-9053f46c-b416-4774-ae04-ac272050a6fc.png">



### 왜?

`RootRepository`를 보시겠습니다.

```ts

export abstract class RootRepository<T> extends Repository<T> {
  constructor(
    @Inject(TransactionManager) private readonly txManager: TransactionManager,
  ) {
   const _entityMavager = txManager.getEntityManager();
    super(RootRepository, _entityMavager);
  }

  ...
}
```

`RootRepository`는 `TransactionManager`를 주입받아 `EntityManager`를 호출하여 저장합니다. 

해당 부분을 디버깅해보면 

<img width="350" alt="image" src="https://user-images.githubusercontent.com/60173534/224259789-27041760-2ab8-4d8c-82ae-13708c6850e6.png">

다음같이 `TransactionManager`를 통해 호출한 `EntityManager`가 `undefined`인 것을 확인할 수 있습니다.

Server flow를 다시 한번 보겠습니다.


```txt
1. AppModule에 등록한 `TransactionMiddleware`을 통해 Nest.js에서 제공하는 namespace에 EntityManager를 등록
2. Service에서 `Transactional` decorator를 통해 namespace에 등록된 EntityManager를 가져와 Repository에 주입
3. Repository에서 주입된 EntityManager를 통해 transaction 및 original Function 실행
```

현재 `AppModule`의 `Middleware`단에서 Route 실행시 `EntityManager`가 등록됩니다.

`RootRepository`는 서비스가 처음 실행될 때 초기화 되기 때문에 namespace에는 `EntityManager`가 등록되지않아 `undefined`가 출력되었습니다.


### 해결방안?

해당 에러에 대한 해결방안은 다음과 같았습니다.

1. **`Middleware` 대신 초기화 진행시 `EntityManager`를 등록하자**
2. **`EntityManager`을 진행시 Typeorm의 Datasoruce를 사용해 Repository에 등록하자**

이에 해당 부분을 만족하며 간편하게 사용할 수 있는 `typeorm-transactional` 라이브러리를 사용하게 됐습니다.




