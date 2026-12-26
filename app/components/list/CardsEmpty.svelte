<script lang="ts">
    import { lc } from '@nativescript-community/l';
    import { colors } from '~/variables';

    export let onScan: () => void;
    export let title: string = lc('no_card_yet_title');
    export let help: string = lc('no_card_yet_help');
    export let actionText: string = lc('scan_card');
    $: ({ colorOnSurfaceVariant } = $colors);
</script>

<stacklayout horizontalAlignment="center" paddingLeft={32} paddingRight={32} {...$$restProps}>
    <!-- the icon of the app: the launcher icon, as the splash screen shows it -->
    <nsimage height={108} horizontalAlignment="center" marginBottom={20} src={__IOS__ ? 'res://logo' : 'res://splash_icon'} stretch="aspectFit" width={108} />
    <label textAlignment="center" textWrap={true}>
        <span fontSize={22} fontWeight="bold" text={title} />
        <span color={colorOnSurfaceVariant} fontSize={16} text={'\n\n' + help} />
    </label>
    <uibutton
        borderRadius={20}
        fontSize={18}
        fontWeight="700"
        height={56}
        horizontalAlignment="center"
        marginTop={22}
        paddingLeft={28}
        paddingRight={28}
        text={actionText}
        variant="contained"
        on:tap={onScan} />
</stacklayout>
