```dataviewjs
console.time("Total");
const current = dv.current().file.link;
const allPages = dv.pages().array();
function asArray(value) {
    if (!value) return [];
    return Array.isArray(value) ? value : [value];
}
console.time("Children map");
const childrenMap = new Map();

for (const page of allPages) {

    const parents = asArray(page.parent_location);

    for (const parent of parents) {

        if (!parent?.path) continue;

        if (!childrenMap.has(parent.path)) {
            childrenMap.set(parent.path, []);
        }

        childrenMap.get(parent.path).push(page);
    }

}

function getChildren(parentLink) {

    const result = [];

    const children = childrenMap.get(parentLink.path) ?? [];

    for (const child of children) {

        result.push(child);

        result.push(
            ...getChildren(child.file.link)
        );

    }

    return result;
}

console.timeEnd("Children map");

const descendants = [
    ...new Map(
        getChildren(current)
            .map(p => [p.file.path, p])
    ).values()
];

function getEntityType(page) {

    if (
        page.type === "location" &&
        page.location_category === "building"
    ) {
        return "building";
    }

    if (
        page.type === "location" &&
        page.location_type === "dungeon"
    ) {
        return "dungeon";
    }

    if (
        page.type === "location" &&
        page.location_type === "district"
    ) {
        return "district";
    }

    if (page.type === "location") {
        return "location";
    }

    return page.type ?? "unknown";
}

function appendLink(cell, value) {
const values = Array.isArray(value)
    ? value
    : (value ? [value] : []);
    
values.forEach((linkValue, index) => {

    if (linkValue?.path) {

        const link = document.createElement("a");

        link.classList.add("internal-link");
        link.setAttribute("data-href", linkValue.path);
        link.href = linkValue.path;
        link.textContent =
            linkValue.display ??
            linkValue.path.split("/").pop().replace(".md", "");

        cell.appendChild(link);

    }
    else {

        cell.appendChild(
            document.createTextNode(linkValue ?? "")
        );

    }

    if (index < values.length - 1) {

        cell.appendChild(
            document.createTextNode(", ")
        );

    }

});
}

function getStatusText(status) {

    switch (status) {

        case "current":
        case "alive":
        case "active":
            return "🟢 Current";

        case "historic":
            return "⚫ Historic";

        case "destroyed":
        case "fallen":
        case "abandoned":
        case "dissolved":
        case "extinct":
        case "inactive":
            return "🔴 Destroyed";

        case "dead":
            return "🔴 Dead";

        default:
            return status ?? "";

    }

}
function sortData(pages) {
return [...pages].sort((a, b) => {

    const valueA = getSortValue(a);
    const valueB = getSortValue(b);

    let result;

    if (
        typeof valueA === "number" &&
        typeof valueB === "number"
    ) {

        result = valueA - valueB;

    }
    else {

        result = String(valueA).localeCompare(
            String(valueB),
            "cs"
        );

    }

    return sortDescending
        ? -result
        : result;

	});
}

function getLinkName(value) {

    const link = Array.isArray(value)
        ? value[0]
        : value;

    return link?.display ??
           link?.path ??
           "";

}

function getSortValue(page) {

    switch (currentSort) {

        case "name":
            return page.file.name;

        case "population":
            return page.population ?? 0;

        case "importance": {

            const order = {
                major: 3,
                medium: 2,
                minor: 1
            };

            return order[page.importance] ?? 0;
            
        }
case "year":
    return page.year ?? 0;
            case "occupation":
    return Array.isArray(page.occupation)
        ? page.occupation.join(", ")
        : (page.occupation ?? "");

case "role":
    return page.role ?? "";
case "leader":
    return getLinkName(page.leader);

case "ruler":
    return getLinkName(page.ruler);

case "owner":
    return getLinkName(page.owner);

case "head":
    return getLinkName(page.head);

case "state":
    return getLinkName(page.state);

case "organization":
    return getLinkName(page.organization);

case "giver":
    return getLinkName(page.giver);

case "capital":
    return getLinkName(page.capital);

case "seat":
    return getLinkName(page.seat);
case "mayor":
    return getLinkName(page.mayor);
    
case "building_type":
    return Array.isArray(page.building_type)
        ? page.building_type.join(", ")
        : (page.building_type ?? "");
        
    case "settlement_type":
    return page.settlement_type ?? "";
    
    case "status": {

    const order = {
        current: 5,
        active: 5,
        alive: 5,

        historic: 4,

        destroyed: 3,
        fallen: 3,
        abandoned: 3,
        dissolved: 3,
        extinct: 3,
        inactive: 3,

        dead: 2
    };

    return order[page.status] ?? 0;

}
    
    case "government":
    return Array.isArray(page.government)
        ? page.government.join(", ")
        : (page.government ?? "");
    
    case "level":
    return page.level ?? 0;
    
    case "org_type":
    return Array.isArray(page.org_type)
        ? page.org_type.join(", ")
        : (page.org_type ?? "");
    
    case "district_type":
    return Array.isArray(page.district_type)
        ? page.district_type.join(", ")
        : (page.district_type ?? "");
    
    case "levels":
    return page.levels ?? 0;

	case "location_type":
    return page.location_type ?? "";
    
    case "levels":
    return page.levels ?? 0;

	case "era":
    return getLinkName(page.era);
    
    case "event_type":
    return Array.isArray(page.event_type)
        ? page.event_type.join(", ")
        : (page.event_type ?? "");

	case "house_type":
    return page.house_type ?? "";
    
    case "subtype":
    return Array.isArray(page.subtype)
        ? page.subtype.join(", ")
        : (page.subtype ?? "");
    
    case "race":
    return getLinkName(page.race);

	case "age":
    return page.age ?? 0;
    
    default:
    return "";
    }
    

}

const entityTypes = [
    "Vše",
    ...new Set(
        descendants
            .map(getEntityType)
            .filter(Boolean)
    )
].sort();

const container = dv.el("div", "");

const filterWrapper = container.appendChild(
    document.createElement("div")
);

filterWrapper.style.marginBottom = "10px";

const searchInput = document.createElement("input");

searchInput.type = "text";
searchInput.placeholder = "Search...";

searchInput.style.marginRight = "10px";
searchInput.style.marginBottom = "10px";

filterWrapper.appendChild(searchInput);
const sortSelect = document.createElement("select");

sortSelect.style.marginRight = "10px";

filterWrapper.appendChild(sortSelect);
const sortDirectionButton = document.createElement("button");

sortDirectionButton.textContent = "⬆";

sortDirectionButton.style.marginRight = "10px";

filterWrapper.appendChild(sortDirectionButton);

sortSelect.appendChild(
    new Option("Name", "name")
);

let currentType = "Vše";
let currentSort = "name";
let sortDescending = false;
const filterButtons = [];

entityTypes.forEach(type => {

    const count = type === "Vše"
        ? descendants.length
        : descendants.filter(p => {
const entityType = getEntityType(p);


            return entityType === type;

        }).length;

    const button = document.createElement("button");

    button.textContent = `${type} (${count})`;
    button.style.marginRight = "5px";
    filterButtons.push({
    type,
    button
});

button.addEventListener("click", () => {

    currentType = type;

    filterButtons.forEach(item => {
        item.button.style.fontWeight = "";
        item.button.style.border = "";
    });

    button.style.fontWeight = "bold";
    button.style.border = "2px solid var(--interactive-accent)";

    renderTable(type);

});

    filterWrapper.appendChild(button);

});
const sortOptions = {

	npc: [
	    ["Name", "name"],
	    ["Race", "race"],
	    ["Age", "age"],
	    ["Importance", "importance"],
	    ["Occupation", "occupation"],
	    ["Role", "role"]
	],

    city: [
        ["Name", "name"],
        ["Population", "population"],
        ["Mayor", "mayor"],
        ["State", "state"],
        ["Type", "settlement_type"],
        ["Status", "status"]
    ],

    state: [
        ["Name", "name"],
        ["Population", "population"],
        ["Government", "government"],
        ["Ruler", "ruler"],
        ["Status", "status"]
    ],

	event: [
    ["Name", "name"],
    ["Type", "event_type"],
    ["Year", "year"],
    ["Era", "era"]
	],

    quest: [
        ["Name", "name"],
        ["Level", "level"],
        ["Giver", "giver"],
        ["Status", "status"]
    ],

    organization: [
        ["Name", "name"],
        ["Leader", "leader"],
        ["Type", "org_type"],
        ["Status", "status"]
    ],

    building: [
		["Type", "building_type"],
		["Subtype", "subtype"],
		["Owner", "owner"]
    ],

    district: [
        ["Name", "name"],
        ["Type", "district_type"]
    ],

    dungeon: [
        ["Name", "name"],
        ["Levels", "levels"]
    ],

	house: [
    ["Name", "name"],
    ["Type", "house_type"],
    ["Head", "head"],
    ["Seat", "seat"],
    ["Status", "status"]
	],

    location: [
        ["Name", "name"],
        ["Type", "location_type"]
    ],

    default: [
        ["Name", "name"]
    ]

};

const tableContainer = container.appendChild(
    document.createElement("div")
	);

sortSelect.addEventListener("change", () => {

    currentSort = sortSelect.value;

    renderTable(currentType);

});

sortDirectionButton.addEventListener("click", () => {

    sortDescending = !sortDescending;

    sortDirectionButton.textContent =
        sortDescending ? "⬇" : "⬆";

    renderTable(currentType);

});

function renderTable(selectedType) {
console.time("Render");

sortSelect.innerHTML = "";

const options =
    sortOptions[selectedType] ??
    sortOptions.default;
    console.log(selectedType);

options.forEach(([label, value]) => {

    sortSelect.appendChild(
        new Option(label, value)
    );

});

sortSelect.value = currentSort;

    tableContainer.innerHTML = "";

let filtered = selectedType === "Vše"
    ? descendants
    : descendants.filter(p => {

const entityType = getEntityType(p);
        return entityType === selectedType;

    });

const searchTerm = searchInput.value
    .toLowerCase()
    .trim();

if (searchTerm) {

    filtered = filtered.filter(p =>
        p.file.name
            .toLowerCase()
            .includes(searchTerm)
    );

}
filtered = sortData(filtered);
console.log(currentSort);

/*
if (selectedType === "location") {

    filtered.sort((a, b) => {

        const typeA = a.location_type ?? "";
        const typeB = b.location_type ?? "";

        return typeA.localeCompare(
            typeB,
            "cs"
        );

    });
}
*/
    const table = document.createElement("table");
    table.className = "dataview table-view-table";

const thead = document.createElement("thead");

if (selectedType === "npc") {

thead.innerHTML = `
    <tr>
        <th>NPC</th>
        <th>Race</th> 
        <th>Age</th>
        <th>Occupation</th>
        <th>Role</th>
        <th>Organization</th>
        <th>Status</th>
        <th>Location</th>
        <th>Importance</th>
    </tr>
`;

}
else if (selectedType === "event") {

    thead.innerHTML = `
        <tr>
            <th>Event</th>
            <th>Type</th>
            <th>Era</th>
            <th>Year</th>
            <th>Location</th>
            <th>Importance</th>
        </tr>
    `;

}
else if (selectedType === "quest") {

    thead.innerHTML = `
        <tr>
            <th>Quest</th>
            <th>Level</th>
            <th>Status</th>
            <th>Giver</th>
            <th>Location</th>
        </tr>
    `;

}
else if (selectedType === "organization") {

    thead.innerHTML = `
        <tr>
            <th>Organization</th>
            <th>Type</th>
            <th>Leader</th>
            <th>Status</th>
            <th>Location</th>
        </tr>
    `;

}
else if (selectedType === "house") {

    thead.innerHTML = `
        <tr>
            <th>House</th>
            <th>Type</th>
            <th>Seat</th>
            <th>Status</th>
            <th>Head</th>
        </tr>
    `;

}
else if (selectedType === "state") {

    thead.innerHTML = `
        <tr>
            <th>State</th>
            <th>Capital</th>
            <th>Population</th>
            <th>Government</th>
            <th>Ruler</th>
            <th>Status</th>
        </tr>
    `;

}
else if (selectedType === "city") {

    thead.innerHTML = `
        <tr>
            <th>City</th>
            <th>Type</th>
            <th>State</th>
            <th>Population</th>
            <th>Mayor</th>
            <th>Capital</th>
            <th>Status</th>
        </tr>
    `;

}
else if (selectedType === "dungeon") {

    thead.innerHTML = `
        <tr>
            <th>Dungeon</th>
            <th>Type</th>
            <th>Levels</th>
            <th>Quest</th>
            <th>Location</th>
        </tr>
    `;

}
else if (selectedType === "building") {

    thead.innerHTML = `
        <tr>
            <th>Building</th>
            <th>Type</th>
            <th>Subtype</th>
            <th>Owner</th>
            <th>Location</th>
        </tr>
    `;

}
else if (selectedType === "district") {

    thead.innerHTML = `
        <tr>
            <th>District</th>
            <th>Type</th>
            <th>City</th>
        </tr>
    `;

}
else {

    thead.innerHTML = `
        <tr>
            <th>Name</th>
            <th>Type</th>
        </tr>
    `;

}
    table.appendChild(thead);

    const tbody = document.createElement("tbody");

filtered.forEach(p => {

    const tr = document.createElement("tr");

    const nameCell = document.createElement("td");
    const link = document.createElement("a");

    link.classList.add("internal-link");
    link.setAttribute("data-href", p.file.path);
    link.href = p.file.path;
    link.textContent = p.file.name;

    nameCell.appendChild(link);

    if (selectedType === "npc") {

    const occupationCell = document.createElement("td");
    occupationCell.textContent =
        Array.isArray(p.occupation)
            ? p.occupation.join(", ")
            : (p.occupation ?? "");

    const roleCell = document.createElement("td");
    roleCell.textContent = p.role ?? "";

const organizationCell = document.createElement("td");

appendLink(organizationCell, p.organization);

const statusCell = document.createElement("td");

statusCell.textContent = getStatusText(p.status);

    const importanceCell = document.createElement("td");
    importanceCell.textContent = p.importance ?? "";

const locationCell = document.createElement("td");

appendLink(locationCell, p.parent_location);

tr.appendChild(nameCell);
const raceCell = document.createElement("td");

appendLink(raceCell, p.race);

const ageCell = document.createElement("td");
ageCell.textContent = p.age ?? "";
tr.appendChild(raceCell); 
tr.appendChild(ageCell);
tr.appendChild(occupationCell);
tr.appendChild(roleCell);
tr.appendChild(organizationCell);
tr.appendChild(statusCell);
tr.appendChild(locationCell);
tr.appendChild(importanceCell);

}
else if (selectedType === "event") {

    const eventTypeCell = document.createElement("td");
    eventTypeCell.textContent =
        Array.isArray(p.event_type)
            ? p.event_type.join(", ")
            : (p.event_type ?? "");

    const eraCell = document.createElement("td");
    eraCell.textContent =
        Array.isArray(p.era)
            ? p.era.map(e => e.path ? e.path.split("/").pop().replace(".md","") : e).join(", ")
            : (p.era?.path
                ? p.era.path.split("/").pop().replace(".md","")
                : (p.era ?? ""));

    const yearCell = document.createElement("td");
    yearCell.textContent = p.year ?? "";

    const importanceCell = document.createElement("td");
    importanceCell.textContent = p.importance ?? "";

const locationCell = document.createElement("td");

appendLink(locationCell, p.parent_location);

tr.appendChild(nameCell);
tr.appendChild(eventTypeCell);
tr.appendChild(eraCell);
tr.appendChild(yearCell);
tr.appendChild(locationCell);
tr.appendChild(importanceCell);

}
else if (selectedType === "quest") {

    const levelCell = document.createElement("td");
    levelCell.textContent = p.level ?? "";

    const statusCell = document.createElement("td");
    statusCell.textContent = p.status ?? "";

const giverCell = document.createElement("td");

appendLink(giverCell, p.giver);

const locationCell = document.createElement("td");

appendLink(locationCell, p.parent_location);

tr.appendChild(nameCell);
tr.appendChild(levelCell);
tr.appendChild(statusCell);
tr.appendChild(giverCell);
tr.appendChild(locationCell);

}
else if (selectedType === "organization") {

    const typeCell = document.createElement("td");
    typeCell.textContent =
        Array.isArray(p.org_type)
            ? p.org_type.join(", ")
            : (p.org_type ?? "");

const leaderCell = document.createElement("td");

appendLink(leaderCell, p.leader);

const statusCell = document.createElement("td");

statusCell.textContent = getStatusText(p.status);

const locationCell = document.createElement("td");

appendLink(locationCell, p.parent_location);

tr.appendChild(nameCell);
tr.appendChild(typeCell);
tr.appendChild(leaderCell);
tr.appendChild(statusCell);
tr.appendChild(locationCell);

}
else if (selectedType === "house") {

    const typeCell = document.createElement("td");
    typeCell.textContent = p.house_type ?? "";

const seatCell = document.createElement("td");

appendLink(seatCell, p.seat);

const statusCell = document.createElement("td");

statusCell.textContent = getStatusText(p.status);

const headCell = document.createElement("td");

appendLink(headCell, p.head);

tr.appendChild(nameCell);
tr.appendChild(typeCell);
tr.appendChild(seatCell);
tr.appendChild(statusCell);
tr.appendChild(headCell);

}
else if (selectedType === "state") {

const capitalCell = document.createElement("td");

appendLink(capitalCell, p.capital);

const populationCell = document.createElement("td");

populationCell.textContent =
    p.population?.toLocaleString("cs-CZ") ?? "";
    
const governmentCell = document.createElement("td");

governmentCell.textContent =
    Array.isArray(p.government)
        ? p.government.join(", ")
        : (p.government ?? "");

const rulerCell = document.createElement("td");

appendLink(rulerCell, p.ruler);

const statusCell = document.createElement("td");

statusCell.textContent = getStatusText(p.status);

tr.appendChild(nameCell);
tr.appendChild(capitalCell);
tr.appendChild(populationCell);
tr.appendChild(governmentCell);
tr.appendChild(rulerCell);
tr.appendChild(statusCell);

}
else if (selectedType === "city") {

const typeCell = document.createElement("td");
typeCell.textContent = p.settlement_type ?? "";

const stateCell = document.createElement("td");

appendLink(stateCell, p.state);
const populationCell = document.createElement("td");

populationCell.textContent =
    p.population?.toLocaleString("cs-CZ") ?? "";
    
const mayorCell = document.createElement("td");

appendLink(mayorCell, p.mayor);

const capitalCell = document.createElement("td");

if (
    p.capital === true ||
    p.capital === "true"
) {
    capitalCell.textContent = "👑";
}
else {
    capitalCell.textContent = "";
}

const statusCell = document.createElement("td");

statusCell.textContent = getStatusText(p.status);

tr.appendChild(nameCell);
tr.appendChild(typeCell);
tr.appendChild(stateCell);
tr.appendChild(populationCell);
tr.appendChild(mayorCell);
tr.appendChild(capitalCell);
tr.appendChild(statusCell);

}
else if (selectedType === "dungeon") {

const typeCell = document.createElement("td");

typeCell.textContent =
    Array.isArray(p.subtype)
        ? p.subtype.join(", ")
        : (p.subtype ?? "");

const levelsCell = document.createElement("td");

levelsCell.textContent = p.levels ?? "";

const questCell = document.createElement("td");

appendLink(questCell, p.related_quest);

const locationCell = document.createElement("td");

appendLink(locationCell, p.parent_location);

tr.appendChild(nameCell);
tr.appendChild(typeCell);
tr.appendChild(levelsCell);
tr.appendChild(questCell);
tr.appendChild(locationCell);

}
else if (selectedType === "building") {

const typeCell = document.createElement("td");

typeCell.textContent =
    Array.isArray(p.building_type)
        ? p.building_type.join(", ")
        : (p.building_type ?? "");

const subtypeCell = document.createElement("td");

subtypeCell.textContent =
    Array.isArray(p.subtype)
        ? p.subtype.join(", ")
        : (p.subtype ?? "");

const ownerCell = document.createElement("td");

appendLink(ownerCell, p.owner);

const locationCell = document.createElement("td");

appendLink(locationCell, p.parent_location);

    tr.appendChild(nameCell);
    tr.appendChild(typeCell);
    tr.appendChild(subtypeCell);
    tr.appendChild(ownerCell);
    tr.appendChild(locationCell);

}
else if (selectedType === "district") {

    const typeCell = document.createElement("td");

    typeCell.textContent =
        Array.isArray(p.district_type)
            ? p.district_type.join(", ")
            : (p.district_type ?? "");

const cityCell = document.createElement("td");

appendLink(cityCell, p.city);

    tr.appendChild(nameCell);
    tr.appendChild(typeCell);
    tr.appendChild(cityCell);

}
else {

        const typeCell = document.createElement("td");

        if (p.type === "location") {
            typeCell.textContent = p.location_type ?? "location";
        }
        else {
            typeCell.textContent = p.type ?? "";
        }

        tr.appendChild(nameCell);
        tr.appendChild(typeCell);

    }

    tbody.appendChild(tr);

});

table.appendChild(tbody);
tableContainer.appendChild(table);

console.timeEnd("Render");
}

const defaultButton = filterButtons.find(
    b => b.type === "Vše"
);

if (defaultButton) {
    defaultButton.button.style.fontWeight = "bold";
    defaultButton.button.style.border = "2px solid var(--interactive-accent)";
}

renderTable("Vše");

searchInput.addEventListener("input", () => {
    renderTable(currentType);
});
console.timeEnd("Total");
```
