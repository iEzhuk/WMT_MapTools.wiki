<table border="0">
    <caption><h1>Module Time</h1></caption>
    <thead>
        <tr>
            <th scope="col" align="center" width="35%">Параметр</th>
            <th scope="col" align="center" width="65%">Описание</th>
       </tr>
    </thead>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Время на миссию</code>
            </td>
            <td valign="top">
                Время через которое миссия завершается.<br>
                <br>
                <strong>Возможные значение:</strong><br>
                    <li><strong>NUMBER</strong> - время в минутах</li>
                    <br>
                :warning: отсчет времени начинается после окончания времени на подготовку<br>
                :warning: отсчет идет в реальном времени (не игровом)
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Побеждающая сторона</code>
            </td>
            <td valign="top">
                Определяет сторону, которая побеждает по окончанию времени.<br>
                <br>
                <strong>Возможные значение:</strong><br>
                <li>Ни одна из сторон</li>
                <li>Восток</li>
                <li>Запад</li>
                <li>Независимые</li>
                <li>Гражданские</li>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Сообщение об окончании</code>
            </td>

            <td valign="top">
                Сообщение, которое показывает на экране, когда миссия завершается по окончанию времени.<br>
                <br>
                <strong>Возможные значение:</strong><br>
                <li><strong>STRING</strong> - любое текстовое сообщение</li>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Время на подготовку</code>
            </td>

            <td valign="top">
                Определяет время выделенное на подготовку.<br>
                <br>
                <strong>Возможные значение:</strong><br>
                <li><strong>NUMBER</strong> - время в минутах</li>
                <br>
                :warning: во время подготовки игрок не может стреть, покидать стартовую зону и заводить технику
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Размер стартовой зоны</code>
            </td>

            <td valign="top">
                Задает размер стартовой зоны, которую не может покидать игрок во время на подготовку.<br>
                <br>
                <strong>Возможные значение:</strong><br>
                <li><strong>NUMBER</strong> - дистанция в метрах</li>
            </td>
        </tr>
    </tbody>
    <tbody>
        <tr>
            <td valign="top">
                :black_small_square: <code>Удаление пустых слотов</code>
            </td>

            <td valign="top">
                Задает время через которое происходит удаление пустых слотов.<br>
                <br>
                <strong>Возможные значение:</strong><br>
                <li><strong>NUMBER</strong> - время в минутах</li>
                <br>
                :warning: в случае включения времени на подготовку боты удаляются в не зависимости от этого параметра<br>
                :warning:  при заходе на слот юнит помечается, как игровой и не будет удален<br>
                :warning: командир отделения может отменить удаление юнита
            </td>
        </tr>
    </tbody>
</table>