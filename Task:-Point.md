<table border="0">
    <caption><h3>Task: Point</h3></caption>
    <thead>
        <tr>
            <th scope="col" align="center" width="35%">Параметр</th>
            <th scope="col" align="center" width="65%">Описание</th>
       </tr>
    </thead>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Маркер</code>
            </td>
            <td valign="top">
                Маркер определяет границы зоны<br>
                <br>
                <strong>Возможные значение:</strong><br>
                    <li>Zone1</li>
                    <li>Zone2_a, Zone2_b<li> 
            </td>
        </tr>
        </tr>
             <td valign="top">
                :black_small_square: <code>Сторона по-умолчанию</code>
            </td>
            <td valign="top">
                Определяет принадлежность зоны одной из сторон при старе миссии<br>
                <br>
                <strong>Возможные значение:</strong><br>
                    <li>Никто</li>
                    <li>Запад<li>
                    <li>Восток</li>
                    <li>Независимые<li> 
                    <li>Гражданские</li>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Сообщение</code>
            </td>
            <td valign="top">
                Сообщение при захвате зоны.<br>
                <br>
                :warning: сообщение видно всем, включая спектатор<br>
                :warning: сообщение не появляется, если оставить поле пустым<br>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Кол-во для защиты</code>
            </td>
            <td valign="top">
                Задает минимальное число обороняющих<br>
                <br>
                :warning: если число больше или ровно заданному числу, то захват зоны не возможен<br>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Кол-во для захвата</code>
            </td>
            <td valign="top">
                Задает минимальное число атакующих<br>
                <br>
                :warning: если число больше или ровно заданному числу, то при условии нахождение в зоне не достаточного число обороняющихся происходит захват зоны<br>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Блокировка</code>
            </td>
            <td valign="top">
                Блокирует зоны после одного захвата(потери) зоны<br>
                <br>
                <strong>Возможные значение:</strong><br>
                    <li>Включено</li>
                    <li>Выключено<li>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Легкий захват</code>
            </td>
            <td valign="top">
                Возможность захвата зоны любым количеством атакующих при условии отсутвия в зоне обороняющих<br>
                <br>
                <strong>Возможные значение:</strong><br>
                    <li>Включено</li>
                    <li>Выключено<li>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Минимальная высоты</code>
            </td>
            <td valign="top">
                Задает нижнюю границу по высоте отсносительно повехрности.</br>
                </br>
                :warning: дает возможность делать зоны на воде или на верхних этажах зданий
                :warning: на земле высота считается относительно повехности земли
                :warning: на воде высота считается относительно повехности воды
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Максимальная высоты</code>
            </td>
            <td valign="top">
                Задает верхнюю границу по высоте отсносительно повехрности.</br>
                </br>
                :warning: делает невозможным захват зоны парашутистами или воздушной техникой
                :warning: на земле высота считается относительно повехности земли
                :warning: на воде высота считается относительно повехности воды
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Автоматическая потеря</code>
            </td>
            <td valign="top">
                При отсутсвии в зоне обороняющих, зона автоматически становится ничейной</br>
                </br>
                :warning: если включена блокировка зоны, то после потери зоны захватить зону будет невозможно
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Таймер</code>
            </td>
            <td valign="top">
                Задает промежуток времени при захвате или потери зоны</br>
                </br>
                :warning: таймер распространяется на все случаи смены владельца зоны</br>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Условие</code>
            </td>
            <td valign="top">
                Дополнительное условие которое должны быть выполнено, для захвата или потери зоны</br>
                </br>
                :warning: если вы не знаете точно, что делаете, не трогайте</br>
                :warning: проверяейте правильность условие перед использоваем</br>
            </td>
        </tr>
    </tbody>
</table>