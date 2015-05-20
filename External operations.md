## Flow
HTTP-запрос к `vhost xop` → XOP → `provider.process_request()` → XOP → `provider.generate_response()` → HTTP-ответ

## Model
### Состояния
* new

Новая операция

* checked
* pending
* confirmed
* cleared
* canceled

Отменённая операция

### Параметры
* Gateway (Шлюз)

Идентификатор, используемый при обработке. Эта же строка используется для регистрации точки входа
в провайдере. Пример:
```
entry_points="""\
		[netprofile.xop.gateways]
		gate_name = netprofile_dummy_provider:DummyProvider
	"""
```

=== Temp
Из старого NP:
```
case 'NEW':
                case 'PND':
                    return array('CHK', 'CNF', 'CNC', 'CLR');
                case 'CHK':
                    return array('PND', 'CNC');
                case 'CNF':
                    return array('CLR', 'CNC');
                case 'CLR':
                case 'CNC':
                    return array();
                default:
                    break;
```
Возвращает список возможных переходов, сейчас это не проверяется.
В базе есть тригер `before_update`, который при установке стейта в `CLR` перечисляет средства на счёт
