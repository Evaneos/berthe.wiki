There is 2 ways to do a query:

(**recommended**)
```php

$tasksQuery = <<<EOQ
UPDATE tasks
SET done = %s
WHERE id = %s
EOQ;

$this->db->query($tasksQuery, array('done' => $done, 'id' => $id));
```


Or

```php

$tasksQuery = <<<EOQ
UPDATE tasks
SET done = ?
WHERE id = ?
EOQ;

$this->db->query($tasksQuery, array($done, $id));

```